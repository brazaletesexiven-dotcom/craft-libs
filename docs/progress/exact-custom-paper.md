# Exact paper on parametrized Windows drivers

Experimental backport of https://github.com/storytold/craft-libs/pull/161 (head 86607a0e6b3f265918a23e183617b848dea47f9a) onto 98f178f25fc331ed06c91f17f8c5dab3624b22d8. No duplicate upstream PR is opened.

Named fixed papers retain priority. When an exact-size sheet has no fixed match, size an advertised CustomMediaSize or PSCustomMediaSize within the provider's ranges, in portrait order when possible. Placeholder defaults are not treated as fixed paper. Both dimensions, orientation, scaling and existing driver options are validated before sending. Custom forms additionally require both dimensions after ticket validation and the GDI DEVMODE round trip. No brand names, queue addresses, private driver data, automatic route retries or UI changes are included.

Tests use synthetic Print Schema XML and standard physical sizes, with no captured printer data. They cover parameter replacement, size limits, both orientations, changed sizes and missing dimensions. Formatting was checked locally with Rust 1.100.0. Windows type checking and tests must run on the cloud runner; no local linker or SDK was installed. No physical print has been performed.

This experimental fork intentionally uses an unmerged backport while the upstream proposal is pending. Do not repin production apps until review and hardware validation are complete.
