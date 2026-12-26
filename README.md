# Installing the OpenCA PKI Trust Anchors

This guide explains, step by step, how to install the OpenCA PKI Trust
Anchors (Root CAs) on your operating system and browser, so that
certificates issued by the OpenCA Labs post-quantum (ML-DSA) PKI are
trusted on your machine.

> **Development and testing only.** The OpenCA PKI hierarchies are provided
> for development, interoperability testing and experimentation, without
> warranty. Do **not** install them on production or shared machines, and
> remove them when you no longer need them (see [Removing the Trust Anchors](#removing-the-trust-anchors)).

**Need help?** Questions, problems, or contributions (e.g., instructions for
another OS or browser)? Write to **[ocapki-support@openca.org](mailto:ocapki-support@openca.org)**.

## Trust Anchors, what they are and why you need them

**What these Trust Anchors are used for.** They secure the OpenCA Labs
website and services. Once installed, you can reach them with a browser
that supports ML-DSA in TLS (e.g., Chrome, Edge, Opera). Mozilla Firefox
currently does not support ML-DSA in TLS, and no official date for its
support is available.

## Use the Trust Anchors (in real life)

After installing the trust anchors, you can test the support in your applications such
as browsers that support ML-DSA by visiting the PQC-enabled OpenCA Labs websites:

* [Apache-Served OpenCA Labs Website](https://www.openca.org:4443) (ML-DSA-87 Root)
* [NGINX-Served OpenCA Labs Website](https://www.openca.org:8443) (ML-DSA-87 Root)

Additionally, here are some details about some limitations observed in current browser
implementations that you might want to be aware of:

- **Key exchange note.** The servers are configured with stronger PQC key
exchange (KEX) parameter sets (e.g., P384 + ML-KEM-1024 and the pure
variants of ML-KEM). However, all the browsers we tested appear to
implement only the X25519MLKEM768 hybrid. We hope implementations will
catch up with the combinations standardized in RFC 10024, adding the
remaining hybrid combinations and pure ML-KEM deployments (e.g.,
ML-KEM-1024).

- **Browser support note.** As of now, only certain browsers support ML-DSA in TLS. Chrome, Edge, and Opera have experimental support, while Firefox does not yet support it. Keep your browser updated to benefit from the latest PQC features.

In order to verify what algorithms and certificates are used in your browsing sessions,
you can use CTRL+SHIFT+I (or F12) to open the browser's developer tools and inspect the security details of the connection.

Here's an example of how to check the security details in Chrome:

1. Open the developer tools (CTRL+SHIFT+I or F12).
2. Go to the "Security" tab.
3. Click on "View certificate" to inspect the certificate chain and verify that the ML-DSA Root CA is trusted.

Similar steps can be followed in other browsers that support ML-DSA.

![Example: Checking Security Details in Chrome](resources/example-security-details-view.png)

---

## Contents

- [Installing the OpenCA PKI Trust Anchors](#installing-the-openca-pki-trust-anchors)
  - [Trust Anchors, what they are and why you need them](#trust-anchors-what-they-are-and-why-you-need-them)
  - [Use the Trust Anchors (in real life)](#use-the-trust-anchors-in-real-life)
  - [Contents](#contents)
  - [1. What you will install](#1-what-you-will-install)
  - [2. Download the files](#2-download-the-files)
  - [3. Windows (system-wide trust)](#3-windows-system-wide-trust)
  - [4. Google Chrome](#4-google-chrome)
  - [5. Mozilla Firefox](#5-mozilla-firefox)
  - [6. macOS and Linux (command line)](#6-macos-and-linux-command-line)
    - [macOS](#macos)
    - [Linux (Debian / Ubuntu)](#linux-debian--ubuntu)
    - [Linux (Fedora / RHEL / CentOS)](#linux-fedora--rhel--centos)
  - [7. Verify the installation](#7-verify-the-installation)
  - [Removing the Trust Anchors](#removing-the-trust-anchors)
  - [Getting help and contributing](#getting-help-and-contributing)

---

## 1. What you will install

OpenCA publishes three independent trust hierarchies, one for each ML-DSA
parameter set. Each has its own Root CA (the Trust Anchor):

| Trust Anchor | Algorithm | Root CA subject |
|---|---|---|
| ML-DSA-87 Root | ML-DSA-87 | `O = OpenCA Labs, CN = MLDSA 87 PKI - ROOT CA01` |
| ML-DSA-65 Root | ML-DSA-65 | `O = OpenCA Labs, CN = MLDSA 65 PKI - ROOT CA01` |
| ML-DSA-44 Root | ML-DSA-44 | `O = OpenCA Labs, CN = MLDSA 44 PKI - ROOT CA01` |

You can install all three (recommended) or only the ones you need.

> **Note:** Trusting a Root CA is necessary but not sufficient. The
> application and its TLS library must also support ML-DSA certificates for
> connections to succeed. Support varies by browser and version; see the
> notes in each section.

## 2. Download the files

Two download options are available. Use whichever matches the instructions
for your platform below.

**Option A - the whole Trust Store (all three Roots in one file)**

* [`ocapki-trust-store.p7b`](https://github.com/openca/ocapki-trust-anchors/raw/refs/heads/main/ocapki-trust-store.p7b) (PKCS#7 bundle, used on Windows and Firefox)

**Option B - the individual Root CA files**

  * [ML-DSA-87 Root](https://github.com/openca/ocapki-trust-anchors/raw/refs/heads/main/trust-anchors/ocapki-mldsa87-root.cer) (`ocapki-mldsa87-root.cer`)
  * [ML-DSA-65 Root](https://github.com/openca/ocapki-trust-anchors/raw/refs/heads/main/trust-anchors/ocapki-mldsa65-root.cer) (`ocapki-mldsa65-root.cer`)
  * [ML-DSA-44 Root](https://github.com/openca/ocapki-trust-anchors/raw/refs/heads/main/trust-anchors/ocapki-mldsa44-root.cer) (`ocapki-mldsa44-root.cer`)

> **Tip:** Make sure you download the **raw** file, not the GitHub web page
> that displays it. The links above already point to the raw files. When
> saving the three `root.cer` files, give them distinct names (for example
> `ocapki-mldsa87-root.cer`, `ocapki-mldsa65-root.cer`,
> `ocapki-mldsa44-root.cer`) because they share the same file name.

---

## 3. Windows (system-wide trust)

Installing the Trust Anchors in the Windows certificate store makes them
trusted by all applications that use the Windows store (for example Edge and
Windows-integrated tools).

1. Download [`ocapki-trust-store.p7b`](https://github.com/openca/ocapki-trust-anchors/raw/refs/heads/main/ocapki-trust-store.p7b) (raw file download).
2. **Double-click** the downloaded `.p7b` file. It opens in the Windows
   certificate manager.
3. **Double-click** the **Certificates** folder to show the three Root CA
   certificates it contains.
4. For **each** of the three certificates:
   1. **Double-click** the certificate to open it.
   2. Click **Install Certificate...** (or **Import**).
   3. Choose **Current User** (or **Local Machine** to trust it for all
      users; this requires administrator rights), then click **Next**.
   4. Select **Place all certificates in the following store**, click
      **Browse...**, and choose **Trusted Root Certification Authorities**.
   5. Click **Next**, then **Finish**.
   6. Confirm the security warning with **Yes** after checking that the
      certificate matches the table in [section 1](#1-what-you-will-install)
      (see also [Verify the installation](#7-verify-the-installation)).
5. Repeat for the remaining certificates.

You can check the result by running `certmgr.msc` and looking under
**Trusted Root Certification Authorities > Certificates** for the three
`MLDSA ... PKI - ROOT CA01` entries.

> **Note:** Windows may display ML-DSA certificates with limited details,
> depending on the Windows version and its level of ML-DSA support.

---

## 4. Google Chrome

1. Download the three individual Root CA files (see
   [Option B](#2-download-the-files)):
   * [ML-DSA-87 Root](https://github.com/openca/ocapki-trust-anchors/raw/refs/heads/main/trust-anchors/ocapki-mldsa87-root.cer)
   * [ML-DSA-65 Root](https://github.com/openca/ocapki-trust-anchors/raw/refs/heads/main/trust-anchors/ocapki-mldsa65-root.cer)
   * [ML-DSA-44 Root](https://github.com/openca/ocapki-trust-anchors/raw/refs/heads/main/trust-anchors/ocapki-mldsa44-root.cer)
2. Open Chrome's certificate manager by pasting this address in the
   address bar (Chrome blocks clicking `chrome://` links from web pages):

   ```
   chrome://certificate-manager/localcerts/usercerts
   ```

   Alternatively: **Settings > Privacy and security > Security > Manage
   certificates**, then choose **Local certificates**.
3. In the **Trusted certificates** section, click **Import**.
4. Select one of the downloaded Root CA files and confirm.
5. Repeat for each of the three Root CA files.
6. Restart Chrome.

> **Note:** On Windows and macOS, Chrome can also use certificates trusted
> by the operating system, so completing [section 3](#3-windows-system-wide-trust)
> (or the macOS steps in [section 6](#6-macos-and-linux-command-line)) may
> be enough. Importing the files in Chrome limits the trust to Chrome only.

---

## 5. Mozilla Firefox

> **Status:** ML-DSA TLS support is **not yet deployed** in Firefox. You can
> install the Trust Anchors now so that they are ready when support becomes
> available.

1. Download [`ocapki-trust-store.p7b`](https://github.com/openca/ocapki-sdk/raw/refs/heads/main/ocapki-trust-store.p7b) (raw file download).
2. Open the browser **Settings** (Preferences) and select **Privacy & Security**.
3. Scroll down to **Connection and software security** and click
   **Advanced Settings**.
4. Scroll to the end of the page and click **Manage Certificates** to open
   the Certificate Manager.
5. Make sure the **Authorities** tab is selected (select it if needed).
6. Click **Import...** and choose the downloaded Trust Store.
7. When prompted, select **Trust this CA to identify websites** and click
   **OK**. Do this for each of the three Trust Anchors (Roots) in the Trust
   Store.

> **Tip:** If Firefox does not accept the `.p7b` file, import the three
> individual Root CA files listed in [Option B](#2-download-the-files)
> instead, one at a time, with the same steps.

---

## 6. macOS and Linux (command line)

These instructions apply to the individual Root CA files saved as
`ocapki-mldsa87-root.cer`, `ocapki-mldsa65-root.cer` and
`ocapki-mldsa44-root.cer` (see [section 2](#2-download-the-files)).

### macOS

Using the graphical interface:

1. Double-click a Root CA file to open it in **Keychain Access**.
2. Add it to the **login** (current user) or **System** keychain.
3. Double-click the imported certificate, expand **Trust**, and set
   **When using this certificate** to **Always Trust**.
4. Repeat for each Root CA.

Using the command line:

```bash
sudo security add-trusted-cert -d -r trustRoot \
  -k /Library/Keychains/System.keychain ocapki-mldsa87-root.cer
```

Repeat the command for the other two files.

### Linux (Debian / Ubuntu)

The files must have a `.crt` extension:

```bash
sudo cp ocapki-mldsa87-root.cer /usr/local/share/ca-certificates/ocapki-mldsa87-root.crt
sudo cp ocapki-mldsa65-root.cer /usr/local/share/ca-certificates/ocapki-mldsa65-root.crt
sudo cp ocapki-mldsa44-root.cer /usr/local/share/ca-certificates/ocapki-mldsa44-root.crt
sudo update-ca-certificates
```

### Linux (Fedora / RHEL / CentOS)

```bash
sudo cp ocapki-mldsa*-root.cer /etc/pki/ca-trust/source/anchors/
sudo update-ca-trust
```

> **Note:** The files are PEM-encoded. Tools that use their own trust
> store (for example Firefox, or Java) must be configured separately.

---

## 7. Verify the installation

Before trusting a Root CA, check that the file you downloaded is the
expected one by comparing its SHA-256 fingerprint. With OpenSSL:

```bash
openssl x509 -in ocapki-mldsa87-root.cer -noout -subject -fingerprint -sha256
```

| Trust Anchor | SHA-256 fingerprint |
|---|---|
| ML-DSA-87 Root | `5C:37:34:91:55:9E:11:DF:84:F2:92:0B:B8:61:6D:8A:1F:31:20:B5:92:11:DE:71:9E:A7:FC:7F:08:1F:DE:5A` |
| ML-DSA-65 Root | `81:99:4E:D7:E0:58:0A:81:27:A1:17:96:69:68:16:F2:04:FF:23:C6:AC:43:D2:98:51:B4:B0:E5:EE:F7:7E:F3` |
| ML-DSA-44 Root | `9B:BE:99:6F:92:ED:91:00:FD:B7:5F:44:1E:91:BE:7C:33:ED:B0:2E:6B:B1:CE:28:C7:99:1A:45:8C:09:9A:63` |

(OpenSSL 3.5 or later is needed to read ML-DSA certificates. If a
fingerprint does not match, do not install the certificate and contact
[ocapki-support@openca.org](mailto:ocapki-support@openca.org).)

---

## Removing the Trust Anchors

When you no longer need them, remove the Trust Anchors from the same place
where you installed them:

* **Windows:** run `certmgr.msc`, open **Trusted Root Certification
  Authorities > Certificates**, then delete the three `MLDSA ... PKI - ROOT
  CA01` certificates.
* **Chrome:** open `chrome://certificate-manager/localcerts/usercerts`,
  select each Root, and remove it.
* **Firefox:** in **Manage Certificates > Authorities**, select each
  OpenCA Labs entry and click **Delete or Distrust...**.
* **macOS:** open **Keychain Access**, select each Root, and delete it.
* **Linux:** delete the `.crt` files from
  `/usr/local/share/ca-certificates/` (Debian / Ubuntu, then run
  `sudo update-ca-certificates --fresh`) or from
  `/etc/pki/ca-trust/source/anchors/` (Fedora / RHEL, then run
  `sudo update-ca-trust`).

---

## Getting help and contributing

For questions, further instructions, or to contribute improvements (new
platforms, browsers, corrections), contact
**[ocapki-support@openca.org](mailto:ocapki-support@openca.org)**.
