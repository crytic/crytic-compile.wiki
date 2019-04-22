- [General compilation options](#general-compilation-options)
- [Solc options](#solc-options)
- [Truffle options](#truffle-options)
- [Embark options](#embark-options)
- [Default values](#default-values)

### General compilation options
- `--compile-force-framework`: Force the compile to a given framework (truffle, embark, dapp, etherlime, etherscan) (`compile_force_framework`)
- `--compile-remove-metadata`: Remove the metadata from the bytecodes (`compile_remove_metadata`)
- `--compile-custom-build`: Replace platform specific build command (`compile_custom_build`)

### Solc options
- `--solc`: Specify a custom solc binary path (`solc`)
- `--solc-remaps`: Add remapping (`solc_remaps`)
- `--solc-args`: Add custom solc arguments. Example: --solc-args "--allow-path /tmp --evm-version byzantium" (`solc_args`)
- `--solc-disable-warnings`: Disable solc warnings (`solc_disable_warnings`)
- `--solc-working-dir`: Change the default working directory (`solc_working_dir`)

### Truffle options
- `--truffle-ignore-compile`: Do not run truffle compile (`truffle_ignore_compile`)
- `--truffle-build-directory`: Use an alternative truffle build directory (`truffle_build_directory`)
- `--truffle-version`: Use a local version of Truffle (npx)  (`truffle_version`)

### Embark options
- `--embark-ignore-compile`: Do not run embark build (`embark_ignore_compile`) 
- `--embark-overwrite-config`: Install @trailofbits/embark-contract-export and add it to embark.json (`embark_overwrite_config`)

Embark needs the [`embark-contract-export`](https://github.com/crytic/embark-contract-info) plugin. You can install it manually, and add it to `embark.json`, or use `--embark-overwrite-config` to do it automatically.

### Default values

```
{
    'compile_force_framework': None,
    'compile_remove_metadata': False,
    'compile_custom_build': None,
    'solc': 'solc',
    'solc_remaps': None,
    'solc_args': None,
    'solc_disable_warnings': False,
    'solc_working_dir': None,
    'truffle_version': None,
    'truffle_ignore_compile': False,
    'truffle_build_directory': 'build/contracts',
    'embark_ignore_compile': False,
    'embark_overwrite_config': False,
    'dapp_ignore_compile': False,
    'etherlime_ignore_compile': False,
    'etherlime_compile_arguments': None,
}
```

