# AGENTS.md for CMSIS-FreeRTOS

## Relevant files

- PDSC: `ARM.CMSIS-FreeRTOS.pdsc`
- SCVD: `CMSIS/RTOS2/FreeRTOS/FreeRTOS.scvd`
- Generate documentation: `Documentation/Doxygen/gen_doc.sh`
- Build pack: `gen_pack.sh`
- Example projects: `CMSIS/RTOS2/FreeRTOS/Examples/Examples.csolution.yml`

## Updating the PDSC

- A development release must have a version ending in `-dev`.
- Begin each `-dev` release entry's notes with `Active Development ...`. Describe
  each change on its own line below it, starting with `- `.

  ```text
  Active Development ...
  - Add ...
  - Update ...
  - Enhance ...
  - Correct ...
  - Remove ...
  ```

- Change the CMSIS API version only for an API revision.
- Bump an `attr="config"` file version only when that file's configuration options change.

## Updating the FreeRTOS kernel

### Import the release

1. Download the latest stable release asset from the [FreeRTOS-Kernel releases](https://github.com/FreeRTOS/FreeRTOS-Kernel/releases).
   Compare the bundled and extracted `include/task.h` versions and review the changes in `History.txt`.
2. Directory `Source/` is the destination for FreeRTOS kernel asset files. Replace its contents
   with the extracted release and remove obsolete files.
   Throughout the import exclude: `.git*`, `*.spdx*`.
   Verify that the remaining files match the release byte for byte.

### Review compatibility and update metadata

- Check API and behavior changes, configuration and object layouts, and ports used by
  CMSIS-RTOS2, including TrustZone and Event Recorder. If an incompatibility affects
  the wrapper, show the trigger and impact with code references and ask the user
  before changing wrapper behavior. Continue independent work.
- Update the version and download link in `README.md` and the version in SCVD.

### Update PDSC

- Follow the general rules in [Updating the PDSC](#updating-the-pdsc).
- In the current development release notes, add only
  `- Update the FreeRTOS kernel to {version}.`
  Use the value of `tskKERNEL_VERSION_NUMBER` from `Source/include/task.h`,
  including its leading `V` and without the quotes.
- Update the kernel version fields in the PDSC.

### Validate before opening a pull request

1. Build the example projects against the updated local pack. Run the built examples
   when a suitable target or simulator is available and check their expected behavior.
   Record which examples ran and why any were skipped.
2. Generate the documentation and review it for correctness.
3. Build the pack with `gen_pack.sh`. Verify the PDSC paths and check that the pack
   artifact contains the updated kernel files.

All three builds must complete without errors or warnings before opening the pull request.

### Open the pull request and check GitHub Actions

- After validation passes, create a GitHub pull request with all intended changes and new
  release files. In the description, summarize the old and new kernel versions and the
  validation results. Describe any changes that may affect CMSIS-RTOS2 wrapper behavior,
  including the affected API, the conditions that trigger the change, and the expected impact.
- Ask a maintainer to approve and run the GitHub Actions workflows. Report CI as pending
  until results are available for the latest pull request revision.
  - [Build pack](.github/workflows/pack.yml) generates the documentation and CMSIS pack and checks the pack with `packchk`.
  - [Build examples](.github/workflows/Build_Examples.yml) builds the example targets against the updated local pack.
  - [RTOS2 Validation](.github/workflows/cmsis_rv2.yml) builds and runs the CMSIS-RTOS2 test suite against the updated local pack.
- Check the published Test Results check and JUnit reports even when the workflow is
  green. Compare failures and skips with `Documentation/Doxygen/src/technical_data.md`
  and `cmsis_rtos2_validation.txt`. Check why a test was skipped before documenting
  a feature as unsupported.
- Record CI outcomes on the pull request. Link the runs and call out any failed,
  skipped, or pending checks.

## Releasing the pack

### Versions

Placeholders:
- {version_release} is the CMSIS-FreeRTOS pack release version and shall be
  - the version of bundled FreeRTOS kernel (without V, without quotes)
  - specific version if it was requested
- {version_freertos} is the version of bundled FreeRTOS kernel (without V, without quotes)
- {version_rtos2} is the version of Cclass="CMSIS" Cgroup="RTOS2" Csub="FreeRTOS" components
- {version_prev_pack} is the version of the previous CMSIS-FreeRTOS pack release
- {notes_development} are the development notes from the PDSC below "Active Development ..."

Placeholders in templates shall be replaced with actual content.

### Create the Git tag

Create an annotated Git tag at the latest commit on `main` or at the specific commit
requested for the release. Tag the commit with its development PDSC as it stands.

Tag name shall be "v{version_release}" (without quotes).

Use below template for tag message:

```txt
FreeRTOS {version_freertos}

Updates and bugfixes:
{notes_development}
```

### Draft GitHub release
- Pin the release to created tag
- Use "CMSIS-FreeRTOS {version_release}" for release title
- Use below template to draft a release notes:

  ```md
  ### Release Notes

  This pack is based on FreeRTOS-Kernel Version {version_freertos} licensed under the MIT license.

  Changes since {version_prev_pack}:
  {notes_development}

  It contains the following CMSIS Software Components:
  - CMSIS:RTOS2:FreeRTOS {version_rtos2}
  - RTOS: Bundle "FreeRTOS" components:
    - Config [FreeRTOS | CMSIS RTOS2]
    - Core
    - Coroutines
    - Event Groups
    - Stream Buffer
    - Message Buffer
    - Heap [Heap_[1-5]]
    - Timers
    - TrustZone

  Prerequisites:

  - ARM CMSIS pack version 6.0.0 or higher

  Supported Processors:

  - Cortex-M0, M0+, M3, M4, M7, M23, M33, M35P, M52, M55, M85, Star-MC3
  - Cortex-A9

  Supported Compilers:

  - ARM Compiler 6
  - IAR
  - GCC
  - CLANG
  - XC32
  ```

### Release

Publishing the GitHub release triggers the [Build pack workflow](.github/workflows/pack.yml).
During the build, `gen_pack.sh` sets the release version and date in the generated PDSC
and populates its release notes from the annotated tag message. Confirm that the workflow
succeeded and produced `ARM.CMSIS-FreeRTOS.{version_release}.pack` before reopening development.

### After publishing a release

Open PR with commit that updates the `<releases>` block in PDSC.
Replace the release entry with the next development version. Increment the patch version
and append `-dev` (example: 11.3.3 -> 11.3.4-dev).
Reset the notes to just `Active Development ...` so subsequent changes can be listed below it.
