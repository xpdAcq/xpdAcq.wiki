Run the commands.

```
conda activate <environment>
conda list pdfstream
conda list xpdacq
conda list diffpy.pdfgetx
```

* `PDFstream` and `XpdAcq` are up-to-date.

Open the `~/ipython/profile_collection` and check `999-load.py`.

* It used `UserInterface` to create objects.
* It registered all detectors.

Put the new start-up files, such as `twodetectors.py`, in the folder.

* New start-up files are put in the right order.

Open the configuration file for the servers and check the options.

* Its format is up-to-date.
* It filled in all detector names in the `detectors` and `image_fields`.

Start the server.

* No error messages show up.
* Three servers started.

Start the `bsui`.

* `bsui` started with no errors.

Start the tests.