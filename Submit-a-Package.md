# Submit a Package to the NEMESIS Package Store

> [!TIP]
> Test your package on a real head unit (install it, use it, uninstall it) before submitting it to the Store.

Packages in the [NEMESIS Package Store](https://xwtk.cloud/services/nemesis#package-store) install from the website or from NEMESIS Manager, and anyone with an xwtk.Account can submit one.

## Steps

### 1. Create an xwtk.Account

Sign up at [account.xwtk.cloud](https://account.xwtk.cloud/). Skip this if you already have one.

### 2. Build Your Package

A package is a zip with `NEMESIS.data` inside. Use descriptor `version=1.1` and fill in the keys the store displays:

```ini
[nemesis]
version=1.1
id=vendor.tool
name=My Tool
type=tool
package-version=1.0
short-desc="One line, at most 64 characters."
os="any"
models="any"
depends=""
```

- `id` is yours once you submit it. Nobody else can use it, in any spelling.
- `os` and `models` set the compatibility color each user sees, so match them to what you tested. `depends` is checked at install; add `!id` for any package yours can't be installed alongside.
- Older descriptors are still accepted, but every user sees the package in yellow with a may-not-be-compatible warning.

The full format and the builder are in [Packages](Packages).

### 3. Test It on a Head Unit

Install it from a USB drive, use it, then uninstall it. Check that the unit is back exactly as it was.

### 4. Open the Portal

Sign in at [portal.xwtk.cloud/nemesis](https://portal.xwtk.cloud/nemesis/) and choose **Submit a new package**.

### 5. Upload the Zip

Enter the package's repository as an `https://` address. The portal checks the zip and shows what it read from your descriptor.

### 6. Check the Details and Submit

If it all looks right, choose **Submit for approval**. From then on, the package ID is reserved for your account.

### 7. Wait for the Review

The portal shows your submission's status, and the reason if it's rejected. Once approved, the package appears in the store with the Community badge.

### 8. Publish Updates

On your package, choose **Submit new version** and upload a zip with the same ID and a higher `package-version`. The current version stays listed until the new one is approved.
