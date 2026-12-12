---
title: Linux bash default Pack
---

Packs contain bash scripts which have been compressed and converted to a
base64 string.  This is a convenient way to copy a set of bash scripts
into a linux environment using only a command line terminal.

<script>
  let packText=`# --------------------------------------------------------------------------------------------------
# CONTENTS: calc, calc.md, cls, cls.md, file-watch-do, file-watch-do.md
# --------------------------------------------------------------------------------------------------
# FILE: calc
# --------------------------------------------------------------------------------------------------
echo 'H4sIAAAAAAACA5VV23LiRhB9n6/oHZQF2eABkidArvItjmvjS63xE4tdugxoYkmjzEhgx+bf0yOBAK/tEFUJie7Tp3v6pt
oXlmvFPJEwnszAc3VIQh6lDxl/yhxKro4uzwjg5buRDy04kXHsJgFEIuGFLI/cTCpC7m6PzjeQI5lmQiZ6DIMVCv8eEnJ9M7y4vr
otkK3wtdUy3op/5roN5RyMBIz/A1LCBMJEknHl+pmY8Qr9p5snfghuAhtaaHi+vRHaikQjiRb/cA2DmRvl/LCiOZHJjKtsJYdMwr
fjJlzifY73EO+bY6Q5Pbs9+X5RxF/YXiSQhess4Pkg1xzqT3WYSAVxHmUijZ6bpVSVUmORKj4TMteguEYQUh/dDf+4/l6wxn8lud
L8YCqyMPcOhMSsd9vdNqGE1IrcPJjk9+BO8wAPDjSk0DByuygfaF+JNDuAOfceAq79N3AUa5Fx8HIRBVyRitGhHxSXki2qT3Cp6z
8+xDz2uHJowCcunq4I+1ToNHKfMRPulAO6xUIFMFEyLhJSdRwpAA0bXopcuPNHqBdv7L5oMIvBC+ROpw8JomGx1C2baqlt90Fqg0
kV9gXQ67IVe3TLKoevX+Hqd7TQuddg96NRT2P8vDce77MmUNoEq21XJHcmsB5QFC4JpDYM24YtE4F0LAzhQ1Zpb8VR0sgqmuBz6w
CtZapH+/vJ2JH9qok3r0D7I9QGfYiciCfTLGwYp2ICjegwntsQz50IaRxKl0GcXZ2ia9OfDWEyJwZOgr/7+3Z5/gkeHH5p7Wn81T
8SjCOeN4s4xLhZ+BNjWNRhMBgAtapyUrIgRPMMWjyXkIoUW0JEUIOh4m4GeWJ0M1cJ14twMF1tZpkrJVUTCiSOlLEqZZoQPMJoBF
YNCf+GNozHfdM/CZ6haBx8cj+UQIfqGayXdq22xxa4Zsp5lIrjAOBrXAwrNegnkUGHTAQhZigfcCAdajV8DI5lccqKXdY9ZAGfsS
SPIpvC6yusoXQZEbVWMgqOg4XaDK2CtwtH81BEvDR66fRaCwpfKotALlcobgyrg9FW9a12pY3pc9W099Ou3OyAMgubhdjS4qm3BP
11H71dtpW7HZftJq2HX4zIJCxTOf/QYbWYK1erRbzjYv754MfQw/J3TXLf0X47Rm2jfNcYO3e6/SWcddrd37DGZej2e9aX/2G9A8
X5LhQ78Ax35tmB7Ob/kX3K6OF4P35U8D17S2PmEZvHjF3h3NpDUvOtopo9sR97bIrbkAErn4pZL6t5WrApfeO4/KCuuZbkS8a6Zv
esPNuvfQb1dfSmSVe27ySn4nHAKmHvTVupoXC43h27ZYVrt0TqUEwyEsiEk38Bsfw0ipkJAAA=
' | base64 -d | gunzip > calc; chmod u+x calc
# --------------------------------------------------------------------------------------------------
# FILE: calc.md
# --------------------------------------------------------------------------------------------------
echo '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
AA
' | base64 -d | gunzip > calc.md
# --------------------------------------------------------------------------------------------------
# FILE: cls
# --------------------------------------------------------------------------------------------------
echo 'H4sIAAAAAAACA5WQT0sDMRDF7/kU4/ZQhXZb7Umhh1KLVrCV/jkplOzurDs2myzJpGu/vdkVFAWhhpx+mffmvXTOBt7ZQU
J6gPoAiXSFKFBVO8Z3HkdiMXmcCQgnVQ76MFUoLTDakrRUIHUGlWc+fqPE5zlaIbbryd2XUojb2Xq6mj9t5stFC081ioWYbDf3y1
WrKt+0tw7jV+LCJzGZEOlqeHktIiE60OZWpPEGtg4zIA1REcF5wy/aauBSSxXHUGOyy9Clv8YDdsQYdpPKQosvx3F0auBI/PD+j7
CS6X5XYpmgHUchLqWul2EuveLQzyFDH72BiqoASUEHNhYlg9fN20FakolCBzJcDWitsT1oJ41uVZ/MNX+VGXS6yyBVLY8OamP3kJ
N1DEwlgjU+5HQGuKYUY1FZ0pxD92U4Gj2PHroibVr9gT8A8l8R+VQCAAA=
' | base64 -d | gunzip > cls; chmod u+x cls
# --------------------------------------------------------------------------------------------------
# FILE: cls.md
# --------------------------------------------------------------------------------------------------
echo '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
Yx7x22E3omh6f/ArQmmoWsDAAA
' | base64 -d | gunzip > cls.md
# --------------------------------------------------------------------------------------------------
# FILE: file-watch-do
# --------------------------------------------------------------------------------------------------
echo 'H4sIAAAAAAACA7VWbW/bNhD+zl9xY+zabqLYHtAPcyxvReOsAdakaBL0g+saskTZXCRSJam4QZP/viMlS1bSFBnWCYZB8O
6ee3vupL1f+rlW/SUXfSZuYBnoNVmzJFsY9tX4lJy9fjclgE/ME+ZtAhOuvUiCBx/tEQJ3D12pIOKKhUaq2x4EIgIWoNjwlAE3wD
WkMuIxZxGoXKBZKNMU1Q4Jubp4/ef3XMxkZrgUeg5j50MEKZvAuDScwGx7hCxQKDNM6cmckPP3l6fnZxfEQXrxnefFin3JmQhvYa
xZKEWkJ05onwtmwKwZ1DoyhnDNwmsNXECpfwjHLA7yxGUyLG8x9uPpxZsPp86hQ3x+UZxPq4VKpf6GmzW6tJLKzPpzyE+W7/XV5d
vzD4XO3yJXmh2uEChfHnLbpl8Hw98IJXvgmppwwUZwpREHPdE1ha6977m+gw4Vz8whbNhyETEdPlDHa80Ng2XOk4gpUiH6tJH3bt
qPqeDyTVm6ZOppWlDSiOH/cJAF4fWiUPNpVHSXEizUMddZEtxCroMVdoIpfoPWsZKpa001HMQpdHvwzRU/2FxDx536nx2lW334Br
k/PAKB2nBfykp6ltLBEUhtdTLFhQF6XnB+RBtWObx4AWcnaKHzZbf/eTYbaYyfjebz/f4BUHoArUGvArmygY2A4mUJILVFaBp6Ng
LptzCEJ1FlrxFHASOraKIfW0doLTM9298Xc18eVTO3+0Q6nKE0OoLET5hYmXXXOuUxdJNJuulBuvEThPEpLYOYnh2j6xjb3OW2cn
zsC/zf3+8V+ceYOLS9lxr/9SeBcaSbAxcHnx84f3wO9x0Yj8dAW1U7KbknROM28FguIeMZUoInsAeXigUGcmFlN4HiwTJhGgL8CW
BKSXUATlMKZ1XcabLnsL4igA01Yst8dWC5aWnopg1l42LiJoRc/DWdvl9cnr6b+kM02W6bH28ly9b3AU78ltVghwUCtcpTJowmm7
Udl9kMWnvgrQwMYD4/gki6OoYBGraGiFc1prktexgIYo2euSMb7dVrHpvGzU6GtPVtOPLu6WMLuLsDo3LWkBzVzPHWGKBt2d2n33
sNJRauZbOdDelXXAyDp1BfNqGW2PDr7+kyHYQkkoIRcnLs0xh5tgcnjzZSnAQrQuJchHaWYcXMIgpwbxZ7ApmNDaGtk2MKvg8WxT
YF61v3wal7CrWGRR4s0XVNtPFbXaeyT9tv2+/aF+0zWqcQcySCtQTP3CIfY/DKuei0L/+AdvZJdOAOtFTIT4EnY9nrDR/VnkU/9F
Mk0up2cTt6GFSv5zj2alA+j9Oq+/QxUIILS60wEPa0U75Oa9ixi9sE11YwgcHhK0130iu/Fey82tfBwn4Y1Jxq8qgcDBS/xOW+rf
32JeAa8KD+tUUFTtHP1tjD9bIjadpuk8N3lQ3dqo2g1sYy4fS7dEsvKK1eSBagoBVhSekser6zqoD/3mNkPZYEK1CndoeNvsPtTo
3dASFxQ8l8C+WGbOhqlSl2s3Calj9Io2oIdvPpkR2Vpsl2deHHVr2xqnVWgljFoocPrOnunnMjkzCWQaveQY/I/oxg3WTa6beHhx
nWkW+ruFNO7z88tMZ5kCU2Fz7kYrRD6J/qc4vaqNVPTYhi+PBGplmCX+/0p+MXu/ofSIq2R+IMAAA=
' | base64 -d | gunzip > file-watch-do; chmod u+x file-watch-do
# --------------------------------------------------------------------------------------------------
# FILE: file-watch-do.md
# --------------------------------------------------------------------------------------------------
echo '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
' | base64 -d | gunzip > file-watch-do.md

`;
</script>

## Contents
```bash
Bad option: -m
```

<button onCLick='copyToClipboard(packText)'>Copy To Clipboard</button>

```bash
# --------------------------------------------------------------------------------------------------
# CONTENTS: calc, calc.md, cls, cls.md, file-watch-do, file-watch-do.md
# --------------------------------------------------------------------------------------------------
# FILE: calc
# --------------------------------------------------------------------------------------------------
echo 'H4sIAAAAAAACA5VV23LiRhB9n6/oHZQF2eABkidArvItjmvjS63xE4tdugxoYkmjzEhgx+bf0yOBAK/tEFUJie7Tp3v6pt
oXlmvFPJEwnszAc3VIQh6lDxl/yhxKro4uzwjg5buRDy04kXHsJgFEIuGFLI/cTCpC7m6PzjeQI5lmQiZ6DIMVCv8eEnJ9M7y4vr
otkK3wtdUy3op/5roN5RyMBIz/A1LCBMJEknHl+pmY8Qr9p5snfghuAhtaaHi+vRHaikQjiRb/cA2DmRvl/LCiOZHJjKtsJYdMwr
fjJlzifY73EO+bY6Q5Pbs9+X5RxF/YXiSQhess4Pkg1xzqT3WYSAVxHmUijZ6bpVSVUmORKj4TMteguEYQUh/dDf+4/l6wxn8lud
L8YCqyMPcOhMSsd9vdNqGE1IrcPJjk9+BO8wAPDjSk0DByuygfaF+JNDuAOfceAq79N3AUa5Fx8HIRBVyRitGhHxSXki2qT3Cp6z
8+xDz2uHJowCcunq4I+1ToNHKfMRPulAO6xUIFMFEyLhJSdRwpAA0bXopcuPNHqBdv7L5oMIvBC+ROpw8JomGx1C2baqlt90Fqg0
kV9gXQ67IVe3TLKoevX+Hqd7TQuddg96NRT2P8vDce77MmUNoEq21XJHcmsB5QFC4JpDYM24YtE4F0LAzhQ1Zpb8VR0sgqmuBz6w
CtZapH+/vJ2JH9qok3r0D7I9QGfYiciCfTLGwYp2ICjegwntsQz50IaRxKl0GcXZ2ia9OfDWEyJwZOgr/7+3Z5/gkeHH5p7Wn81T
8SjCOeN4s4xLhZ+BNjWNRhMBgAtapyUrIgRPMMWjyXkIoUW0JEUIOh4m4GeWJ0M1cJ14twMF1tZpkrJVUTCiSOlLEqZZoQPMJoBF
YNCf+GNozHfdM/CZ6haBx8cj+UQIfqGayXdq22xxa4Zsp5lIrjAOBrXAwrNegnkUGHTAQhZigfcCAdajV8DI5lccqKXdY9ZAGfsS
SPIpvC6yusoXQZEbVWMgqOg4XaDK2CtwtH81BEvDR66fRaCwpfKotALlcobgyrg9FW9a12pY3pc9W099Ou3OyAMgubhdjS4qm3BP
11H71dtpW7HZftJq2HX4zIJCxTOf/QYbWYK1erRbzjYv754MfQw/J3TXLf0X47Rm2jfNcYO3e6/SWcddrd37DGZej2e9aX/2G9A8
X5LhQ78Ax35tmB7Ob/kX3K6OF4P35U8D17S2PmEZvHjF3h3NpDUvOtopo9sR97bIrbkAErn4pZL6t5WrApfeO4/KCuuZbkS8a6Zv
esPNuvfQb1dfSmSVe27ySn4nHAKmHvTVupoXC43h27ZYVrt0TqUEwyEsiEk38Bsfw0ipkJAAA=
' | base64 -d | gunzip > calc; chmod u+x calc
# --------------------------------------------------------------------------------------------------
# FILE: calc.md
# --------------------------------------------------------------------------------------------------
echo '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
AA
' | base64 -d | gunzip > calc.md
# --------------------------------------------------------------------------------------------------
# FILE: cls
# --------------------------------------------------------------------------------------------------
echo 'H4sIAAAAAAACA5WQT0sDMRDF7/kU4/ZQhXZb7Umhh1KLVrCV/jkplOzurDs2myzJpGu/vdkVFAWhhpx+mffmvXTOBt7ZQU
J6gPoAiXSFKFBVO8Z3HkdiMXmcCQgnVQ76MFUoLTDakrRUIHUGlWc+fqPE5zlaIbbryd2XUojb2Xq6mj9t5stFC081ioWYbDf3y1
WrKt+0tw7jV+LCJzGZEOlqeHktIiE60OZWpPEGtg4zIA1REcF5wy/aauBSSxXHUGOyy9Clv8YDdsQYdpPKQosvx3F0auBI/PD+j7
CS6X5XYpmgHUchLqWul2EuveLQzyFDH72BiqoASUEHNhYlg9fN20FakolCBzJcDWitsT1oJ41uVZ/MNX+VGXS6yyBVLY8OamP3kJ
N1DEwlgjU+5HQGuKYUY1FZ0pxD92U4Gj2PHroibVr9gT8A8l8R+VQCAAA=
' | base64 -d | gunzip > cls; chmod u+x cls
# --------------------------------------------------------------------------------------------------
# FILE: cls.md
# --------------------------------------------------------------------------------------------------
echo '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
Yx7x22E3omh6f/ArQmmoWsDAAA
' | base64 -d | gunzip > cls.md
# --------------------------------------------------------------------------------------------------
# FILE: file-watch-do
# --------------------------------------------------------------------------------------------------
echo 'H4sIAAAAAAACA7VWbW/bNhD+zl9xY+zabqLYHtAPcyxvReOsAdakaBL0g+saskTZXCRSJam4QZP/viMlS1bSFBnWCYZB8O
6ee3vupL1f+rlW/SUXfSZuYBnoNVmzJFsY9tX4lJy9fjclgE/ME+ZtAhOuvUiCBx/tEQJ3D12pIOKKhUaq2x4EIgIWoNjwlAE3wD
WkMuIxZxGoXKBZKNMU1Q4Jubp4/ef3XMxkZrgUeg5j50MEKZvAuDScwGx7hCxQKDNM6cmckPP3l6fnZxfEQXrxnefFin3JmQhvYa
xZKEWkJ05onwtmwKwZ1DoyhnDNwmsNXECpfwjHLA7yxGUyLG8x9uPpxZsPp86hQ3x+UZxPq4VKpf6GmzW6tJLKzPpzyE+W7/XV5d
vzD4XO3yJXmh2uEChfHnLbpl8Hw98IJXvgmppwwUZwpREHPdE1ha6977m+gw4Vz8whbNhyETEdPlDHa80Ng2XOk4gpUiH6tJH3bt
qPqeDyTVm6ZOppWlDSiOH/cJAF4fWiUPNpVHSXEizUMddZEtxCroMVdoIpfoPWsZKpa001HMQpdHvwzRU/2FxDx536nx2lW334Br
k/PAKB2nBfykp6ltLBEUhtdTLFhQF6XnB+RBtWObx4AWcnaKHzZbf/eTYbaYyfjebz/f4BUHoArUGvArmygY2A4mUJILVFaBp6Ng
LptzCEJ1FlrxFHASOraKIfW0doLTM9298Xc18eVTO3+0Q6nKE0OoLET5hYmXXXOuUxdJNJuulBuvEThPEpLYOYnh2j6xjb3OW2cn
zsC/zf3+8V+ceYOLS9lxr/9SeBcaSbAxcHnx84f3wO9x0Yj8dAW1U7KbknROM28FguIeMZUoInsAeXigUGcmFlN4HiwTJhGgL8CW
BKSXUATlMKZ1XcabLnsL4igA01Yst8dWC5aWnopg1l42LiJoRc/DWdvl9cnr6b+kM02W6bH28ly9b3AU78ltVghwUCtcpTJowmm7
Udl9kMWnvgrQwMYD4/gki6OoYBGraGiFc1prktexgIYo2euSMb7dVrHpvGzU6GtPVtOPLu6WMLuLsDo3LWkBzVzPHWGKBt2d2n33
sNJRauZbOdDelXXAyDp1BfNqGW2PDr7+kyHYQkkoIRcnLs0xh5tgcnjzZSnAQrQuJchHaWYcXMIgpwbxZ7ApmNDaGtk2MKvg8WxT
YF61v3wal7CrWGRR4s0XVNtPFbXaeyT9tv2+/aF+0zWqcQcySCtQTP3CIfY/DKuei0L/+AdvZJdOAOtFTIT4EnY9nrDR/VnkU/9F
Mk0up2cTt6GFSv5zj2alA+j9Oq+/QxUIILS60wEPa0U75Oa9ixi9sE11YwgcHhK0130iu/Fey82tfBwn4Y1Jxq8qgcDBS/xOW+rf
32JeAa8KD+tUUFTtHP1tjD9bIjadpuk8N3lQ3dqo2g1sYy4fS7dEsvKK1eSBagoBVhSekser6zqoD/3mNkPZYEK1CndoeNvsPtTo
3dASFxQ8l8C+WGbOhqlSl2s3Calj9Io2oIdvPpkR2Vpsl2deHHVr2xqnVWgljFoocPrOnunnMjkzCWQaveQY/I/oxg3WTa6beHhx
nWkW+ruFNO7z88tMZ5kCU2Fz7kYrRD6J/qc4vaqNVPTYhi+PBGplmCX+/0p+MXu/ofSIq2R+IMAAA=
' | base64 -d | gunzip > file-watch-do; chmod u+x file-watch-do
# --------------------------------------------------------------------------------------------------
# FILE: file-watch-do.md
# --------------------------------------------------------------------------------------------------
echo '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
' | base64 -d | gunzip > file-watch-do.md
```
