To get boot devices, use cbmem, part of coreboot project.

Compile and install:

```
cd util/cbmem
make -j8
sudo make install
```

Run it to retrieve the boot devices:

```
sudo cbmem -c | grep "Searching bootorder" >> bootorder.txt
```

Rearrange the order to your needs and add the file to your coreboot.rom:

```
sudo cbfstool coreboot.rom add -f bootorder.txt -n bootorder -t raw
```
