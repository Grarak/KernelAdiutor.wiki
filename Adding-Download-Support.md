## 1. Support for device

The database of the downloads are writing in JSON format. So if you don't have any experience with this kind of format, I would recommend you to use an editor like [jsoneditoronline](https://www.jsoneditoronline.org/).

You have to make sure if your device has already download support by Kernel Adiutor. You can easily check this by opening the app and look for the Downloads Tab.
<br><br>.<img alt="PayPal" width="282" height="500" src="https://raw.githubusercontent.com/Grarak/grarak.github.io/master/download_pics/download_tabs.png" />

If it's there then continue with [2. Support for kernel](https://github.com/Grarak/KernelAdiutor/wiki/Adding-Download-Support#2-support-for-kernel)

If not then open up [downloads.json](https://github.com/Grarak/KernelAdiutor/blob/master/app/src/main/assets/downloads.json)
and add support for your device.

**Example**
```javascript
{
  "vendor": [
    "HTC",
    "htc"
  ],
  "device": [
    "a5",
    "a5chl",
    "a5ul",
    "a5dwg",
    "a5dug",
    "htc_a5",
    "htc_a5chl",
    "htc_a5ul",
    "htc_a5dwg",
    "htc_a5dug"
  ],
  "link": "https://raw.githubusercontent.com/Grarak/KernelAdiutor/master/download/desire816.json"
}
```

**Objects**

* **required** ```vendor``` (_Array_): List of vendor names (_ro.product.manufacturer_ in build.prop)
* **required** ```device``` (_Array_): List of device names (_ro.build.product_ and _ro.product.device_ in build.prop)
* **required** ```link``` (_String_): A link to the device database, you have to create a new file here in [download folder](https://github.com/Grarak/KernelAdiutor/tree/master/download). (e.g. nexus5.json)

## 2. Support for kernel

Open the [download folder](https://github.com/Grarak/KernelAdiutor/tree/master/download) of Kernel Adiutor and edit the database which belongs to your device. If you are not sure which file you have to edit, then jump back to [1. Support for device](https://github.com/Grarak/KernelAdiutor/wiki/Adding-Download-Support#1-support-for-device) and read all steps.

If you found the file belonging to your device, then it will look like this.

```javascript
[
  "https://raw.githubusercontent.com/Grarak/grarak.github.io/master/grakernel/desire816.json",
  "..",
  ".."
]
```

This is a collection of JSON files which contain kernel informations. When adding your kernel, your JSON link must be a blank site without any HTML elements. If you can't host a website, then simply use Github like me, but if you are going to use Github then you have to use the "raw" view of the file.
![raw view](https://raw.githubusercontent.com/Grarak/grarak.github.io/master/download_pics/raw.png)