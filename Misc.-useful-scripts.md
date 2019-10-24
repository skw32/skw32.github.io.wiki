## Bash script to zip up all WAVECARs in specified directory

```
#!/bin/sh

dirToZip='/home/suzannekwallace/Projects/Co_xMn_{3-x}O_4/comparisonStudy_NNandMTP/cleanedSetsABC/labelled/mySetCrelaxations'

echo "This script will zip all WAVECARs present in the directory specified in the script."

echo "Disk usage in dir before:"
du -sh ${dirToZip}

find ${dirToZip} -name "WAVECAR" | sed "s;^;gzip ;" > zip_wavecars
chmod u+x zip_wavecars
./zip_wavecars
rm zip_wavecars

echo "Disk usage in dir after:"
du -sh i${dirToZip}

```