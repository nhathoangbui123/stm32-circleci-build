# STM32 build with CircleCI

An example that builds STM32F103C8T6 firmware on CircleCI for every push. The build runs in a Docker image with the Arm GCC toolchain.

## How it works

1. CircleCI starts the `nhathoangbui1510/stm32-env-image` container.
2. It checks out the code and runs `build.sh`.
3. `build.sh` prints the compiler version and runs `make all`.

## Build on your computer

You need `make` and `arm-none-eabi-gcc`.

```bash
make all
```

## Files

| Path | Content |
|---|---|
| `.circleci/config.yml` | CI pipeline |
| `build.sh` | Build script used by CI |
| `Core/` | Application code |
| `Drivers/` | STM32 HAL and CMSIS |
| `STM32F103C8T6_BuildTest.ioc` | STM32CubeMX project |
