# WCO Data Model App – maintenance page

Static page shown while the WCO Data Model App is offline for maintenance. It gives:

- a notice that the App is offline, with the contact address dm@wcoomd.org
- the fillable DMR form (`forms/WCO_DM_DMR_Form.pdf`), to submit Data Maintenance Requests by e-mail
- the WCO Data Model Version 4.3.0 files (`downloads/v4.3.0/`), plus the full package as one ZIP

The page is plain HTML with no scripts or external resources, so it can be served from any static web server or from GitHub Pages (Settings → Pages → Deploy from branch `main`, root folder).

## Checksums

`downloads/v4.3.0/SHA256SUMS.txt` lists the SHA-256 hash of every file. To verify a download:

```
cd downloads/v4.3.0
sha256sum -c SHA256SUMS.txt
```
