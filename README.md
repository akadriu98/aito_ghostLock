# LSPrivilege profile — Motorola XT2553-3 (`aito`)

Self-contained LSPrivilege **schema v1** kernel profile for:

| | |
|---|---|
| Device | Motorola XT2553-3 (`aito`) |
| Android | 16 (`W1UC36H.96-35-8-1-9`) |
| Kernel release | `6.1.141-android14-11-gd77c4cd65aed-ab14680598` |
| Profile file | [`6.1.141-android14-11-gd77c4cd65aed-ab14680598.conf`](./6.1.141-android14-11-gd77c4cd65aed-ab14680598.conf) |

## Status

Experimental. The offsets and geometry were derived from the target kernel image and a previously successful GhostLock run on the same device, but this profile has **not yet been verified with LSPrivilege**.

## Usage

1. Make sure the device is running the exact kernel release shown above.
2. In LSPrivilege, open **Import offsets.conf (v2)** and select `6.1.141-android14-11-gd77c4cd65aed-ab14680598.conf`.
3. Confirm the import succeeds and the profile has no invalid fields.
4. Cold boot before testing so no existing root or KernelSU state is active. The bootloader must stay locked.

Do **not** import `profile-aito.conf`: it uses the GhostLock schema 4 format and is not an LSPrivilege profile.

## Profile summary

- `schema_version = 1`, `kernel_major = 6`
- Physical layout: `kernel_phys_load = kernel_phys_offset = 0x40000000` (`1073741824`)
- Primary route: `tcp_zerocopy { compact_waiter = 1 }`
- Fallback: `select_stack { waiter_shift = 1 }`
- KernelSnitch: `collisions = 4`, `mm_struct_sz = 1024`
- Credentials: `copy_size = 128`, `usage_offset = 0`, `caps_offset = 40`, `caps_count = 5`, `caps_value = -1`, `ref_count = 0`
- Routes excluded: `multicast_waiter` — LSPrivilege’s native multicast path expects incompatible 5.x geometry and requires `cred.copy_size >= 0xa0` plus a nonzero `ref_count`

## Disclaimer

This is an exploit configuration for a specific kernel build. Flashing, booting, or running it is at your own risk and may cause kernel panics, data loss, or a bootloop. Keep a backup and do not use it on any other kernel release or device variant.
