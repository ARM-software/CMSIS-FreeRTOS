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

1. Build the [example projects](#examples) against the updated local pack. Run the built examples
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
