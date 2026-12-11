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
echo 'H4sIAAAAAAACA7VW33PiNhB+11+xFWYc0hGEm7mHJoE2cyF3mWl+DJDpAzCMsWWsBsuuLF8uc+R/v5VsbIfk2us01QtCu9
pvd79vBa2fenmmeishe1x+hpWXRSTim3Sp+Rc9oOT67GpEAFcoNpw9eNqPWJAAgz/MFjx7DgeJgkAo7utEPXbAkwFwD81axByEBp
FBnAQiFDwAlUu85idxjG5dQu4mZx9fg5glqRaJzBZwajGkF/MhnJYXhzDbbSH1FNo0V9lwQcjN7fTy5npCbEgWbhkLFf8r59J/hN
OM+4kMsqE1mjXhGnTEofZJQvAj7t9nICSU/l0456GXb2wl/fIUcz8fTT6MLy2gjfjjTbGYxgudSv8HoSOENJbqmsGzkb/bvrO76a
ebceHzp8xVxrtrDJSvusLQ9O6o/wuhBaUbIfmAPsuxmeJL2mxuMY9XXH2fQkoe+GoZ8Mz/3wBSz79fFm4DGhRMUEKMIgbO16PevD
vvPRGtHgd0ijCuYyzAIhdCRIgThWASt7FnFIU3W/ARec8zb22YT2KoJN8l9hTDVket1qHV6FNlsp/tdqm0wxeG27Mxjs10NH7F1p
DMvrHXmznuXM6Vu9izYArI7+6Q3pmPYyiNT1iQCGE2A+r0KQwGQFlIYbttfK9ngMJicWJEJq1mskiE2u4mv49Gt8vp5dVo4PQbNr
7J+L5Dn4SCkIvzAUUgaMHFC6rDjbcmJMylb1oOa66Xgac5fLWhdulenBf5hXtZmWXdmbJF2MMqEZubHjgH1uVn2v7UvmpP2te0U5
lDgVKz5TP9mCLJwFIlpA7BbU9/g3Y6ly5sIUuUBiZxpz2xAdavAvDgb+MXBTgHByhWhsl0OsDWGt4fletlOTaoHyWA86GkkOtjmP
ieNLtG21yn75pJ0N69MQzhqPs+o42yyoeSPBHiexkvahQFDGNGs1sWbee/1qkWoE4l5zoa/yJ09eXkhPDM8wmShmQu7WzZ1hcqKG
cRjw4bcttNqCVxj8P6RhWQWtkUl1kITcvzu7tG4UNi2mDcUO6VN7YcXwjbuhIFrdVrYQIU0kTtlmDBj4NVZPx7xIDW01JEHSmVqO
NX5sOtY7sgE40vVb4LZXiBYsRSxT8vrafRIkqyGqRmPR3ScHl+hTxEBnuGv1pYc5BYgPJstgtiHAsO924XnSpv2bHbcJ6CUz8FDW
n+Y5J2qhNZ9Ge/sjrjXfcabWT/YdE6zl51SCqMc3ncEPKbYu6ivn0hFNOGD0mcbvBvD33z+MSy9A2KX52MGwoAAA==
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
echo 'H4sIAAAAAAACA7VW33PiNhB+11+xFWYc0hGEm7mHJoE2cyF3mWl+DJDpAzCMsWWsBsuuLF8uc+R/v5VsbIfk2us01QtCu9
pvd79vBa2fenmmeishe1x+hpWXRSTim3Sp+Rc9oOT67GpEAFcoNpw9eNqPWJAAgz/MFjx7DgeJgkAo7utEPXbAkwFwD81axByEBp
FBnAQiFDwAlUu85idxjG5dQu4mZx9fg5glqRaJzBZwajGkF/MhnJYXhzDbbSH1FNo0V9lwQcjN7fTy5npCbEgWbhkLFf8r59J/hN
OM+4kMsqE1mjXhGnTEofZJQvAj7t9nICSU/l0456GXb2wl/fIUcz8fTT6MLy2gjfjjTbGYxgudSv8HoSOENJbqmsGzkb/bvrO76a
ebceHzp8xVxrtrDJSvusLQ9O6o/wuhBaUbIfmAPsuxmeJL2mxuMY9XXH2fQkoe+GoZ8Mz/3wBSz79fFm4DGhRMUEKMIgbO16PevD
vvPRGtHgd0ijCuYyzAIhdCRIgThWASt7FnFIU3W/ARec8zb22YT2KoJN8l9hTDVket1qHV6FNlsp/tdqm0wxeG27Mxjs10NH7F1p
DMvrHXmznuXM6Vu9izYArI7+6Q3pmPYyiNT1iQCGE2A+r0KQwGQFlIYbttfK9ngMJicWJEJq1mskiE2u4mv49Gt8vp5dVo4PQbNr
7J+L5Dn4SCkIvzAUUgaMHFC6rDjbcmJMylb1oOa66Xgac5fLWhdulenBf5hXtZmWXdmbJF2MMqEZubHjgH1uVn2v7UvmpP2te0U5
lDgVKz5TP9mCLJwFIlpA7BbU9/g3Y6ly5sIUuUBiZxpz2xAdavAvDgb+MXBTgHByhWhsl0OsDWGt4fletlOTaoHyWA86GkkOtjmP
ieNLtG21yn75pJ0N69MQzhqPs+o42yyoeSPBHiexkvahQFDGNGs1sWbee/1qkWoE4l5zoa/yJ09eXkhPDM8wmShmQu7WzZ1hcqKG
cRjw4bcttNqCVxj8P6RhWQWtkUl1kITcvzu7tG4UNi2mDcUO6VN7YcXwjbuhIFrdVrYQIU0kTtlmDBj4NVZPx7xIDW01JEHSmVqO
NX5sOtY7sgE40vVb4LZXiBYsRSxT8vrafRIkqyGqRmPR3ScHl+hTxEBnuGv1pYc5BYgPJstgtiHAsO924XnSpv2bHbcJ6CUz8FDW
n+Y5J2qhNZ9Ge/sjrjXfcabWT/YdE6zl51SCqMc3ncEPKbYu6ivn0hFNOGD0mcbvBvD33z+MSy9A2KX52MGwoAAA==
' | base64 -d | gunzip > file-watch-do; chmod u+x file-watch-do
# --------------------------------------------------------------------------------------------------
# FILE: file-watch-do.md
# --------------------------------------------------------------------------------------------------
echo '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
' | base64 -d | gunzip > file-watch-do.md
```
