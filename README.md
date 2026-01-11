# linux-anomaly-detection

Anomaly analysis of Linux kernel syscalls with PyTorch's LSTM Autoencoder. 

- Dataset: [DongTing: A Large-scale Dataset for Anomaly Detection of the Linux Kernel](https://zenodo.org/records/6627050)
- Mapping: [arch/x86/entry/syscalls/syscall_64.tbl](https://github.com/torvalds/linux/blob/master/arch/x86/entry/syscalls/syscall_64.tbl)
- Jupyterlab analysis: [Konrad_Konieczny_107379_Analiza_anomalii_kernela_Linuxa_autoenkoder_LSTM_PyTorch.ipynb](./Konrad_Konieczny_107379_Analiza_anomalii_kernela_Linuxa_autoenkoder_LSTM_PyTorch.ipynb)

## Dataset

Is not included but the structure looks like `tree -L 2 ./dataset`

```bash
dataset
├── abnormal
│   ├── kernel_v520-729
│   ├── kernel_v530-907
│   ├── kernel_v540-537
│   ├── kernel_v550-806
│   ├── kernel_v560-530
│   ├── kernel_v570-394
│   ├── kernel_v580-313
│   └── kernel_v590-493
├── mapping
│   └── syscall_64.tbl
└── normal
    ├── glibc_2884
    ├── kselftest_170
    ├── ltp_2561
    └── posixtest_1235

16 directories, 1 file
```

## License

[GNU General Public License v3.0](./LICENSE)
