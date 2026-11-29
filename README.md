# matnwb-contrib

An archive of the `+contrib` folder of [MatNWB](https://github.com/NeurodataWithoutBorders/matnwb): MATLAB helper functions that convert Blackrock, TDT and MWorks data to NWB. The repository is read-only and not maintained.

The files and their commit history were copied from MatNWB at commit [`03528b3`](https://github.com/NeurodataWithoutBorders/matnwb/commit/03528b3731bf47d4b91026cd6248f89b641c0612) (2026-11-26), without `+contrib/+tdt/TDTbin2mat.m`, which is software by Tucker-Davis Technologies. Issue and pull request numbers in the commit messages refer to the MatNWB repository.

To convert data from acquisition systems to NWB, use [NeuroConv](https://github.com/catalystneuro/neuroconv).

## Contents

| Folder | Functions | Requires |
|---|---|---|
| `+contrib/+blackrock` | `AddNSFile`, `AddNEVFile`, `get_channel_info` | [NPMK](https://github.com/BlackrockNeurotech/NPMK) |
| `+contrib/+tdt` | `TDT2NWB`, `addECoG`, `addElectrodeTable` | [TDTMatlabSDK](https://github.com/tdtneuro/TDTMatlabSDK) |
| `+contrib/+mworks` | `AddEyePos` | MWorks MATLAB functions |

All functions also require MatNWB on the MATLAB path.

## Use

Add the root folder of this repository to the MATLAB path. The functions are then called by the same names as in MatNWB, for example `contrib.tdt.TDT2NWB`.

`contrib.tdt.TDT2NWB` reads the TDT block with `TDTbin2mat` from TDTMatlabSDK. Add the TDTMatlabSDK folder to the MATLAB path as well.

The code was last updated for the NWB schema in 2019 and has not been tested with current MatNWB releases.

## License

The BSD 2-Clause license in [`LICENSE`](LICENSE), copied from MatNWB, covers all files in this repository.
