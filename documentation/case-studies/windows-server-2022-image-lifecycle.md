<!-- GENERATED FROM SANITIZED PRIVATE ICM SOURCE. DO NOT EDIT DIRECTLY. -->

# Case Study: Windows Server 2022 Image Lifecycle

**Status: INVESTIGATION IN PROGRESS**

## Problem

The build had to distinguish a successfully installed and provisioned operating system from a successfully generalized reusable image.

## Evidence

- Windows installation and unattended setup: **VERIFIED**
- VMware DHCP/networking: **VERIFIED**
- Local automation administrator: **VERIFIED**
- WinRM and Packer provisioning: **VERIFIED**
- Cleanup: **VERIFIED**
- OOBE/Sysprep generalization: **IN PROGRESS**

## Investigation

Earlier `/shutdown` and `/quit` approaches did not complete. A later preservation-first design split OS construction from generalization. Phase one retained a powered-off working OS artifact; phase two cloned it, captured diagnostics, and used abort-on-error so timeout did not delete evidence.

## Root cause

Not yet established. Current evidence isolates the unresolved lifecycle stage to Sysprep/generalization or its shutdown transition, not basic installation, networking, authentication, or provisioning.

## Correction and validation

The preservation architecture is verified. A final Sysprep correction is not yet verified and must not be fabricated. Panther logs and retained diagnostics must drive the next investigation.

## Knowledge retained

**Build success and image-generalization success are separate lifecycle states.** A pipeline should preserve the last known-good state and diagnostic output when finalization fails.
