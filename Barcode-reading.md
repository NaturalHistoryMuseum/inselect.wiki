**DOCUMENTATION FOR BARCODE READING IS CURRENTLY INCOMPLETE AND SPLIT BETWEEN RELEASE DOCUMENTATION AND BUGS**

A lot of information is available in [Issue #88 Decode barcodes on cropped specimen images](https://github.com/NaturalHistoryMuseum/inselect/issues/88)

## Specific instructions for Inlite Clear Image

If you are using the Inlite ClearImage commercial barcode reading SDK (available for Windows only), you will need to:
* Download either `library-0.1.17-32.zip` (if you are using 32-bit Windows) or `library-0.1.17-64.zip` (if you are using 64-bit Windows) below
* Rename the file that you downloaded to `library.zip`
* Close Inselect
* Copy library.zip over the existing file in `C:\Program Files\inselect`, or wherever it was that you installed Inselect

This is due to a bug in the Windows Installer that Inselect uses; see Inselect Issue 130.