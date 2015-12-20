# Python development

## Get version
```
import pyphdi

pyphdi.get_version()
```

## Open file
```
import pyphdi


phdi_file = pyphdi.file()

phdi_file.open("image.vhd")

phdi_file.close()
```

The explicit call to phdi_file.close() is not required.

## Open file using a file-like object
```
import pyphdi


file_object = open("image.vhd", "rb")

phdi_file = pyphdi.file()

phdi_file.open_file_object(file_object)

phdi_file.close()
```

The explicit call to phdi_file.close() is not required.

## Combining pyphdi with pytsk3
```
import pyphdi
import pytsk3


class phdi_Img_Info(pytsk3.Img_Info):
  def __init__(self, phdi_file):
    self._phdi_file = phdi_file
    super(phdi_Img_Info, self).__init__(
        url="", type=pytsk3.TSK_IMG_TYPE_EXTERNAL)

  def close(self):
    self._phdi_file.close()

  def read(self, offset, size):
    self._phdi_file.seek(offset)
    return self._phdi_file.read(size)

  def get_size(self):
    return self._phdi_file.get_media_size()


phdi_file = pyphdi.file()

phdi_file.open("image.vhd")

img_info = phdi_Img_Info(phdi_file)

fs_info = pytsk3.FS_Info(img_info, offset=63 * 512)
```

## Also see
```
import pyphdi

help(pyphdi)
help(pyphdi.file)
```

