# Virtualbadge.io for ILIAS: Administration

Installation, configuration and operation of the plugin "Virtualbadge" (ID `xvbd`). For tutors: [Guide for tutors](Guide-for-tutors).

## How it works

The plugin adds the repository object **Virtualbadge.io**. A tutor places it in a course and links it to a template in Virtualbadge.io. As soon as a learner meets the condition, ILIAS issues the certificate through the Virtualbadge.io API and shows the link in the object.

```mermaid
flowchart LR
    subgraph ILIAS
        A[Learning progress<br/>Test result<br/>Release] --> B[Virtualbadge.io object]
        B --> C[(Queue<br/>cron job)]
        C --> D[Plugin<br/>API client]
    end
    D -- "HTTPS, API key of the organisation" --> E[Virtualbadge.io<br/>API v2]
    E -- "ID, certificate link, status" --> D
    E -- "Email with link" --> F[Learners]
    B -- "Link to the certificate" --> F
```

- ILIAS always opens the connection. Virtualbadge.io never calls ILIAS, no inbound firewall rules are needed.
- Certificates are sent in the background by the ILIAS cron job. The learning progress does not wait for Virtualbadge.io.
- Every issue carries a reference of the ILIAS installation, object and user. If a connection breaks, the next attempt finds the certificate already created and does not issue it twice.

### Issuing a certificate

```mermaid
sequenceDiagram
    participant L as Learner
    participant I as ILIAS
    participant V as Virtualbadge.io API
    L->>I: completes the course
    I->>I: issue queued
    Note over I: cron job "Virtualbadge.io: issue certificates"
    I->>V: GET certificate/ (template and fields, cached for 10 min)
    I->>V: POST recipient/ (name, email, field values, reference)
    V-->>I: recipient ID and certificate link
    I-->>L: link in the object
    V-->>L: email with link (if enabled)
    loop until the document is generated
        I->>V: GET recipient/{id}/
    end
    I->>I: status "Issued", learning progress completed
```

Further calls on request of tutors:

| Action | Call | Effect in Virtualbadge.io |
|---|---|---|
| Send email again | `POST recipient/{id}/send-email/` | same email once more, at most 10 times per certificate, no credit |
| Issue again | `POST recipient/{id}/replace/` | corrected certificate with current data, the old one becomes invalid, no credit |

## Requirements

| Item | Requirement |
|---|---|
| ILIAS | 10.x (branch `release_10`, PHP 8.2–8.3) or 11.x (branch `release_11`, PHP 8.3–8.4) |
| PHP extensions | `curl`, `sodium`, `mbstring`, `json` (all required by ILIAS anyway) |
| Cron | the ILIAS cron job runs, ideally every minute (`php cli/cron.php run-jobs <user> <client_id>`) |
| Learning progress | enabled in **Administration > Learning Progress** |
| Network | outbound HTTPS to `api.virtualbadge.io`, port 443 |
| Virtualbadge.io | organisation with API access, at least one active template, enough credits |
| API key | Virtualbadge.io admin panel, Account Settings, Integration |

Every new certificate uses one credit in Virtualbadge.io, also **Retry issuing** when it creates a new one. Correcting a certificate with **Issue again**, sending the email again and read requests are free.

## Installation

### From the release ZIP

1. Download `Virtualbadge_<version>_ilias10.zip` or `…_ilias11.zip` from [Releases](https://github.com/Virtualbadge-io/ilias-plugin/releases), matching your ILIAS version.
2. Unpack it into `public/Customizing/global/plugins/Services/Repository/RepositoryObject/`, so that the directory `Virtualbadge` contains `plugin.php`.
3. Continue with "Activate" below.

### With git

Run the commands in the ILIAS root directory as the web server user:

```bash
mkdir -p public/Customizing/global/plugins/Services/Repository/RepositoryObject
git clone -b release_11 https://github.com/Virtualbadge-io/ilias-plugin \
    public/Customizing/global/plugins/Services/Repository/RepositoryObject/Virtualbadge
```

Use `-b release_10` for ILIAS 10.

### Activate

```bash
composer dump-autoload --no-dev
php cli/setup.php update --legacy-plugin=Virtualbadge
```

Alternatively install and activate the plugin in **Administration > Extending ILIAS > Plugins**. Then:

1. **Administration > Extending ILIAS > Plugins > Virtualbadge > Configure**: enter the API key and click **Test connection**. The message shows the number of active templates.
2. **Administration > System Settings and Maintenance > General Settings > Cron Jobs**: check that *Virtualbadge.io: issue certificates* (every minute) and *Virtualbadge.io: check issued certificates* (hourly) are active.

### Default permissions

On its first activation the plugin gives the new object type default permissions, following the ILIAS initial permission guideline:

| Role (template) | Permissions on Virtualbadge.io objects |
|---|---|
| Course and group administrator, Author | all, including create in courses, groups and folders |
| Course tutor | visible, read, write (status list), copy, create in courses and folders |
| Course and group member, global role User | visible, read (own certificate) |
| Local Administrator | visible, delete, edit permissions |

Later changes by an administrator are kept: the plugin does this only once.

### Updating

```bash
cd public/Customizing/global/plugins/Services/Repository/RepositoryObject/Virtualbadge
git pull
cd -
composer dump-autoload --no-dev
php cli/setup.php update --legacy-plugin=Virtualbadge
```

With the ZIP: replace the directory `Virtualbadge` with the new one, then run the last two commands. When ILIAS is updated to a new major version, switch the plugin to the matching branch or ZIP first.

## Configuration

**Administration > Extending ILIAS > Plugins > Virtualbadge > Configure**

### One organisation (usual case)

| Setting | Meaning |
|---|---|
| API address | `https://api.virtualbadge.io`; change only if requests go through a proxy. The ILIAS proxy settings are used |
| API key | key of the organisation. Stored encrypted and never shown again; leave the field empty to keep the stored key |
| Calls per hour | own limit per API key (default 200, 0 = no limit). Use the limit agreed with Virtualbadge.io. Further certificates wait and are sent automatically in the next hour |
| Date format | format of dates in template fields: `DD.MM.YYYY`, `YYYY-MM-DD` or `MM/DD/YYYY` |

**Test connection** checks every configured API key. **Certificates in the last 24 hours** shows how many were issued, are waiting or failed.

### Several organisations

Only needed if certificates are issued by several Virtualbadge.io organisations, for example sub-organisations with their own API key.

1. **Organisations**: one line per organisation, `key|name`, for example `hr|Human Resources`. Save.
2. An **API key** and **Calls per hour** field appears for each organisation. Enter the keys, save.
3. **Categories**: one line per mapping, `category = organisation key`; the category by its ref id or import id, the main organisation has the key `main`:
   ```
   123 = hr
   456 = main
   ```

A course uses the mapping of its category or the nearest parent category, otherwise the main organisation. Tutors can only issue with the organisation of their course; ILIAS administrators can choose any organisation.

### Fields for templates

Tutors map each text field of a template to an ILIAS value. Profile fields need no setup. To offer further values:

- **Custom user fields**: in the user administration, allow the custom field for certificates. Only such fields are offered.
- **Course metadata**: create a custom metadata record for the object type *Course* in the ILIAS metadata administration (tab *Custom Metadata*), add the fields and activate it. Courses fill in the values on their *Metadata* tab. See [Guide for tutors](Guide-for-tutors#mapping-fields).

## Operation

### Cron jobs

| Job | Interval | What it does |
|---|---|---|
| Virtualbadge.io: issue certificates | every minute | sends queued certificates, retries temporary errors, checks certificates that are being created (after 30 s, 1, 2, 5, 15, 30 min, then hourly; 10 checks) |
| Virtualbadge.io: check issued certificates | hourly | checks every issued certificate once a day and takes over revoked, replaced or deleted certificates; also checks certificates still being created after the 10 regular checks once a day |

If the cron job does not run, nothing is sent: learners stay at "Being issued".

### Errors and retries

| Situation | Behaviour |
|---|---|
| Virtualbadge.io not reachable, server error | status "Retrying", up to 10 attempts over about 16 hours, then "Error" |
| Hourly limit reached (own or Virtualbadge.io's) | status "Retrying", sent automatically when the limit allows it, not counted as an attempt |
| Empty mapped value, template no longer active, fields not mapped | status "Error" with the reason; the tutor retries after fixing it |
| API key missing or rejected | status "Error"; check the configuration and **Test connection** |
| Generation failed in Virtualbadge.io | status "Error"; check the template and credits, then **Retry issuing** creates a new certificate |

Messages in the status list are written in the ILIAS default language (English or German). Texts from Virtualbadge.io are shown unchanged.

### Logs

The plugin writes to the ILIAS log (root component), messages start with "Virtualbadge.io". Learners who complete but get no certificate are logged at level info as "Virtualbadge.io certificate not issued" with the reason (`noteligible`: not a course member or no read permission; `noemail`: no email address).

### Copy, course reset, privacy

- **Copy**: copying a course or the object copies the settings and field mapping, not the certificates. A trigger object is reset in the copy.
- **Privacy**: to issue a certificate, the plugin sends to Virtualbadge.io the full name (with academic title, if set), email address, issue date, the values of the mapped template fields and a reference. It stores per user and object the status, the links and times of completion and issue. When an ILIAS user is deleted, these records are deleted. Deleting data in ILIAS does not revoke certificates in Virtualbadge.io.

### Security of the API key

API keys are encrypted with libsodium. The encryption key is stored in `<client data directory>/xvbd/secret.key`, outside the web root. If this file is lost, enter the API keys again. The keys are never shown in the form again.

## Uninstalling

Uninstall the plugin in **Administration > Extending ILIAS > Plugins** while it is still **active**: ILIAS deletes the Virtualbadge.io objects first and refuses this for a deactivated plugin. If it is already deactivated, activate it again first. Uninstalling deletes all Virtualbadge.io objects, the plugin tables, settings and the key file. Certificates already issued in Virtualbadge.io stay valid. Then remove the plugin directory.
