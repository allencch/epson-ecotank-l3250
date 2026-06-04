# Epson EcoTank L3250 Arch Linux package

AUR packaging for Epson EcoTank L3250 drivers are not working.
Besides that, to obtain the Linux packages is not easy.
As a result, this project just a local PKGBUILD(s) to build the package locally

To obtain the Debian packages, one can go to the [official page](https://download-center.epson.com/softwares/?device_id=L3250+Series&region=GB&os=XP&language=en). After download, put the files in the corresponding PKGBUILD directories.

Then `makepkg -i` to install the packages.

## CUPS add new printer

1. Installing the packages above.
2. Power on the printer, connect with USB.
3. Start the `cups` systemd service.
4. Go to http://localhost:631
5. Login as admin through the web interface
6. Go to Administration > Find New Printers
7. It should detect the EPSON printer, such as EPSON L3250 Series.
8. At the Add Printer, on the "Privde a PPDF File", add the file `Epson-L3250_Series-epson-inkjet-printer-escpr.ppd.gz`.
   1. The file path can be found by `pacman -Ql epson-escpr`
9. Once add the printer, it should be ready to use.
