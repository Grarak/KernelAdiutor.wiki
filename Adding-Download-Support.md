## 1. Support for device

The database of the downloads are writing in JSON format. So if you don't have any experience with this kind of format, I would recommend you to use an editor like [jsoneditoronline](https://www.jsoneditoronline.org/).

You have to make sure if your device has already download support by Kernel Adiutor. You can easily check this by opening the app and look for the Downloads Tab.
<br><br><img alt="download_tab" width="282" height="500" src="https://raw.githubusercontent.com/Grarak/grarak.github.io/master/download_pics/download_tabs.png" />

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

* **required** ```vendor``` (_Array_): List of vendor names (_ro.product.manufacturer_ in build.prop).
* **required** ```device``` (_Array_): List of device names (_ro.build.product_ and _ro.product.device_ in build.prop).
* **required** ```link``` (_String_): A link to the device database, you have to create a new file here in [download folder](https://github.com/Grarak/KernelAdiutor/tree/master/download) (e.g. nexus5.json).

## 2. Support for kernel

Open the [download folder](https://github.com/Grarak/KernelAdiutor/tree/master/download) of Kernel Adiutor and edit the database which belongs to your device. If you are not sure which file you have to edit, then jump back to [1. Support for device](https://github.com/Grarak/KernelAdiutor/wiki/Adding-Download-Support#1-support-for-device) and read all steps.

If you found the file belonging to your device, then it will look like this.

**Example**
```javascript
[
  "https://raw.githubusercontent.com/Grarak/grarak.github.io/master/grakernel/desire816.json",
  "..",
  ".."
]
```

This is a collection of JSON files which contain kernel informations. When adding your kernel, your JSON link must be a blank site without any HTML elements. If you can't host a website, then simply use Github like me, but if you are going to use Github then you have to use the "raw" view of the file.
![raw view](https://raw.githubusercontent.com/Grarak/grarak.github.io/master/download_pics/raw.png)

Just copy the link of the raw view and insert it in the device JSON file.

## 3. Creating database of kernel

You have to create a JSON file which contains all informations about your kernel. The content of this file should be online on the link you given in [2. Support for kernel](https://github.com/Grarak/KernelAdiutor/wiki/Adding-Download-Support#2-support-for-kernel).

**Example**
```javascript
{
  "name": "<b><font color=\"#FFFFFF\">GraKernel</font></b>",
  "short_description": "A kernel by <b>Grarak</b>",
  "long_description": "Welcome to <b>GraKernel</b>! I'm horrible at naming things, so I just take the first 3 letters of my name and combine it with kernel. In this Application you can find all advanced kernel features!<br><br>I'm a hobby Android Developer since 3 years.<br><a href=\"http://www.github.com/Grarak\">My Github Profile</a>",
  "logo": "https://avatars1.githubusercontent.com/u/2061518",
  "xda": "http://forum.xda-developers.com/desire-816/orig-development/kernel-grakernel-t2857866",
  "github": "https://github.com/Grarak/grakernel-msm8226",
  "google_plus": "https://plus.google.com/u/0/101665005278935743165",
  "paypal": "https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=DXV926WDYKP5Q",
  "features": [
     "..",
     ".."
  ],
  "downloads": [
     "..",
     ".."
  ]
}
```

**Objects**

* **required** ```name``` (_String_) (_you can use [HTML elements](https://github.com/Grarak/KernelAdiutor/wiki/Adding-Download-Support#html-elements)_): Name of your kernel.
* **required** ```short_description``` (_String_) (_you can use [HTML elements](https://github.com/Grarak/KernelAdiutor/wiki/Adding-Download-Support#html-elements)_): A short description of your kernel, I would recommend a maximum usage of 32 characters (_[HTML elements](https://github.com/Grarak/KernelAdiutor/wiki/Adding-Download-Support#html-elements) do not count_).
* **required** ```long_description``` (_String_) (_you can use [HTML elements](https://github.com/Grarak/KernelAdiutor/wiki/Adding-Download-Support#html-elements)_): A long description of your kernel.
* **required** ```logo``` (_String_): A picture which represents your kernel. The app will scale it down automatically if it's too big (width or height above 1920).
* ```xda``` (_String_): A link to XDA kernel thread or your XDA profile.
* ```github``` (_String_): A link to kernel sources or your Github profile.
* ```google_plus``` (_String_): A link to kernel G+ Community or your G+ profile.
* ```paypal``` (_String_): Donation link
* ```features``` (_Array_): _See [here](https://github.com/Grarak/KernelAdiutor/wiki/Adding-Download-Support#features)_
* **required** ```downloads``` (_Array_): _See [here](https://github.com/Grarak/KernelAdiutor/wiki/Adding-Download-Support#downloads)_

### Features

This is an _Array_ which contains a list of features your kernel has. This is not required, so if you don't want to add this, leave it.

**Example**

```javascript
"features": [
  "Build with Google Toolchain 4.7",
  {
    "name": "CPU Governors",
    "items": [
      "interactive",
      "ondemand (default)",
      "userspace",
      "powersave",
      "performance"
    ]
  }
]
```

That list would look like this.
<br><br><img alt="features" width="365" height="300" src="https://raw.githubusercontent.com/Grarak/grarak.github.io/master/download_pics/features.png" />

I hope ```"Build with Google Toolchain 4.7"``` is clear (_you can use [HTML elements](https://github.com/Grarak/KernelAdiutor/wiki/Adding-Download-Support#html-elements) here too_).
If you want to use the second Object then let me explain it.

```javascript
{
  "name": "CPU Governors",
  "items": [
    "interactive",
    "ondemand (default)",
    "userspace",
    "powersave",
    "performance"
  ]
}
```

**Objects*

* **required** ```name``` (_String_): The name of the category.
* **required** ```items``` (_Array_): A list of features which belong to the category (_you can use [HTML elements](https://github.com/Grarak/KernelAdiutor/wiki/Adding-Download-Support#html-elements) in the Strings_).

The order of _Strings_ and _Objects_ doesn't matter. You can do whatever you want.

**For instance**

```javascript
"features": [
  "..",
  {
    "name": "..",
    "items": [
      ".."
    ]
  },
  "..",
  "..",
  "..",
  {
    "name": "..",
    "items": [
      ".."
    ]
  },
  {
    "name": "..",
    "items": [
      ".."
    ]
  }
]
```

### Downloads

This is an _Array_ which contains all downloads of your kernel. It's required apparently, otherwise this whole thing wouldn't make sense.

**Example**

```javascript
"downloads": [
  {
    "name": "0.3.1",
    "description": "<b>Only for <i>4.4</i> and <i>CM based ROMs</i></b>",
    "url": "https://github.com/Grarak/grarak.github.io/raw/master/a5/0.3.1.img",
    "md5sum": "02621769da1d5cc020c8ab503b20d797",
    "install_method": "dd if=$FILE of=/dev/block/platform/msm_sdcc.1/by-name/boot",
    "changelog": [
      "switch to CAF kernel"
    ]
  },
  {
    "name": "0.3",
    "description": "<b>Only for <i>4.4</i> and <i>Sense based ROMs</i></b>",
    "url": "https://github.com/Grarak/grarak.github.io/raw/master/a5/grakernel/gk_0.3.zip",
    "md5sum": "b6a2a025bd2251a399b831ff2244a7f3",
    "changelog": [
      "add support for a5ul",
      "disable zram by default"
    ]
  }
]
```

As you can see this _Array_ contains various _Objects_. The example above will look like this
<br><br><img alt="downloads" width="412" height="500" src="https://raw.githubusercontent.com/Grarak/grarak.github.io/master/download_pics/downloads.png" />

**Example**

```javascript
{
  "name": "0.3.1",
  "description": "<b>Only for <i>4.4</i> and <i>CM based ROMs</i></b>",
  "url": "https://github.com/Grarak/grarak.github.io/raw/master/a5/0.3.1.img",
  "md5sum": "02621769da1d5cc020c8ab503b20d797",
  "install_method": "dd if=$FILE of=/dev/block/platform/msm_sdcc.1/by-name/boot",
  "changelog": [
    "switch to CAF kernel"
  ]
}
```

**Objects**

* **required** ```name``` (_String_) (_you can use [HTML elements](https://github.com/Grarak/KernelAdiutor/wiki/Adding-Download-Support#html-elements)_): Name of the download.
* ```description``` (_String_) (_you can use [HTML elements](https://github.com/Grarak/KernelAdiutor/wiki/Adding-Download-Support#html-elements)_): A description of the download.
* **required** ```url``` (_String_): Download link (MUST BE A DIRECT DOWNLOAD). The file should be a zip, if ```install_method``` is not declared.
* **required** ```md5sum``` (_String_): MD5 of the download. Just to make sure that the downloaded file afterwards is not corrupted.
* ```install_method``` (_String_): Here you can decide what should happen with the downloaded file. It's basically a shell command which will get executed (MUST BE A ONE LINER). As you can see in the example, you can use "$FILE" to refer to the file location. If you don't declare ```install_method``` then the app will automatically reboot into recovery and flash your file as a ZIP. **Note**: After executing ```install_method``` it will reboot the phone.
* ```changelog``` (_Array_) (_you can use [HTML elements](https://github.com/Grarak/KernelAdiutor/wiki/Adding-Download-Support#html-elements)_): A list of changes of this download.

## 4. Submit

You wrote the database for your kernel successfully and [jsoneditoronline](https://www.jsoneditoronline.org/) did not find any errors? Then congratulations! Now just send me a pull request and I will merge it as soon as possible.

But you want to test your database first? No problem! Just create "downloads.json" in ```/data/data/com.grarak.kerneladiutor/files/downloads.json``` and the app will read your created file instead of [the builtin downloads file](https://github.com/Grarak/KernelAdiutor/blob/master/app/src/main/assets/downloads.json).

**Note**: if "downloads.json" is malformed then the app will not show the download tab!

### HTML elements

With HTML elements you can decide how your text will look like ([more informations](http://www.grokkingandroid.com/android-quick-tip-formatting-text-with-html-fromhtml/)).

Italic: ```<i></i>```<br>
Bold: ```<b></b>```<br>
Underlined: ```<u></u>```<br>
Colored text: ```<font color="#FF0000">Red text</font>```<br>
Clickable weblink: ```<a href="https://www.google.com/">Google</a>```<br>
New Line: ```<br>```

[More possibilities](http://www.grokkingandroid.com/android-quick-tip-formatting-text-with-html-fromhtml/)