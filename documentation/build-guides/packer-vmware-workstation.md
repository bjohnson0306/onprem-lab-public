<!-- GENERATED FROM SANITIZED PRIVATE ICM SOURCE. DO NOT EDIT DIRECTLY. -->

# Packer with VMware Workstation

## Verified build process

For Windows Server 2022, the following workflow is verified:

1. Validate the exact Server 2022 ISO and SHA-256.
2. Use VMware Workstation Pro 26H1 with EFI firmware, a SATA disk, NAT, and DHCP.
3. Boot the ISO and process the Server 2022-specific Autounattend file.
4. Install index 2, Windows Server 2022 Standard Evaluation (Desktop Experience).
5. Create the operator-credentialed local `ansible` administrator.
6. Enable initial-lab WinRM HTTP/5985, Basic authentication, AllowUnencrypted, and the required firewall access.
7. Let Packer authenticate through WinRM, validate administrator access, provision the guest, and perform targeted cleanup.

These steps are verified independently of final image generalization. Packer's temporary communicator address may be an operator-verified VMware DHCP lease; this does not configure a static address in Windows.

## Current Sysprep issue

Sysprep generalization is not verified. Both `/generalize /oobe /quiet /shutdown` and `/generalize /oobe /quiet /quit` failed to complete during historical attempts. The retry is now split into a durable OS-build artifact and a separate full-clone Sysprep attempt.

Build phase one with `packer build -only=windows-server-2022-os.vmware-iso.os_build .`. After it is powered off and verified, build phase two with `packer build -on-error=abort -only=windows-server-2022-sysprep.vmware-vmx.sysprep .`. The `abort` error policy is mandatory: it preserves the phase-two VM when Sysprep stalls or fails, while the working phase-one artifact remains independently available.

The 2026-08-08 run proved this preservation path. Phase one succeeded and shut down; phase two timed out after 45 minutes 57 seconds, Packer skipped cleanup, and the phase-two clone remained powered on. Treat a timeout as a diagnostic handoff, not a cue to delete or immediately rebuild the VM.

For the next authorized diagnostic build:

1. Preserve the working VM even if Sysprep fails.
2. Before Sysprep, copy `C:\Windows\Panther` and `C:\Windows\System32\Sysprep\Panther` to a timestamped `C:\PackerDiagnostics\Sysprep` directory.
3. Record pending reboot, servicing, Windows Update, CBS, setup-state, relevant process/service, and event-log evidence.
4. Run one controlled `Sysprep.exe /generalize /oobe /quiet /quit` attempt.
5. Monitor Sysprep and log progress without imposing a short timeout while logs continue changing.
6. If successful, verify generalization in the logs and run `shutdown.exe /s /t 5 /f /d p:4:1` exactly once.
7. If failed or hung, preserve the VM, output, logs, process state, and last successful component. Do not blindly retry.

Do not describe a Server 2022 artifact as generalized until this evidence is verified.

## Future and deferred work

- VMware Tools
- Static networking and final DNS
- Domain membership and server roles
- Kerberos or WinRM HTTPS
- Credential rotation and LAPS
- Security hardening and STIG baseline
- Automated post-clone IP discovery

These items are not part of the current Sysprep diagnosis.
