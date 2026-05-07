# Samsung GalaxyBook4 FocalTech FT9365 libfprint Install

I am Using a samsung galaxybook 4 (base model) with an FocalTech FT9365 (2808:6553) fingerprint reader.
these are the install steps i followed to make my fingerprint scanner usable.
This patch of libfprint will hopefully be merged in the future, but for now this is the solution i am using.

I am running Linux Mint 22.3 (Kernel 6.17)

 ~Ryan

merge request in question: [# focaltech_moc: Add support for 2808:6553](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/554#f0e8eca190ac113a37e07fd53414e31fe9a2bbef)

---
# My Install Steps
## 1. Install dependencies
Update `apt`
```bash
sudo apt update
```

install dependencies for the meson build system used by `libfprint`:
```bash
sudo apt install -y \
    git \
    meson \
	ninja-build \
	build-essential \  
	pkg-config \  
	libglib2.0-dev \  
	libgusb-dev \  
	libusb-1.0-0-dev \  
	libnss3-dev \  
	libpixman-1-dev \  
	libudev-dev \  
	libgudev-1.0 \
	libgirepository1.0-dev \  
	gtk-doc-tools \  
	libcairo2-dev \
	libssl-dev
```

btw: There is probably a better way to install the dependencies but i just added what was needed for every build error i got. This also means there could be missing ones for your machine
## 2. Clone the repository
``` bash
git clone --branch focaltech-support \
	https://gitlab.freedesktop.org/sid1803/libfprint.git
```

This clones the 'focaltech-support' branch from the repository. If the branch cannot be found check if it was merged into the main branch. If it was merged it could already be waiting as a download.

[Merge Request (status)](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/554#f0e8eca190ac113a37e07fd53414e31fe9a2bbef)

after cloning the repository enter the directory:
```bash
cd libfprint
```

## 3. Configure the Meson build

Create a build directory:
```bash
meson setup build
```

If that succeeds, compile it:
```bash
meson compile -C build
```

## 4. Install it
Install system-wide:
```bash
sudo meson install -C build
```

## 5. Refresh linker cache
```bash
sudo ldconfig
```

## 6. Restart Service
```bash
sudo systemctl restart fprintd
```

verify detection with:
```bash
fprintd-enroll
```

this command will let you enroll your right index finger

## 7. Enable Fingerprint Authentication
In mint you can follow the steps in the 'fingerprints' application if you enrolled your right index with the command from before you wil see a green box around the 'right index' fingerprint.

