Hello Guys,

Today,I want share with you how can you solve **"Spyder update takes forever"** on Anaconda 3.

**1.Step:** Download Anacoda

![image](https://user-images.githubusercontent.com/107027513/200611246-dfb467cd-f544-47f3-ab9a-62b66bba741c.png)


You download Anaconda then Anaconda Nevigator offer updates,then you click and updated Anaconda.
What hapen at the next?

![image](https://user-images.githubusercontent.com/107027513/200615179-b55ad938-3684-4c9d-886c-11c2d691c387.png)


You click launch button for Spyder and Spyder

![image](https://user-images.githubusercontent.com/107027513/200615599-7c93f437-1b81-4584-9bbf-758eacf4fd65.png)


![image](https://user-images.githubusercontent.com/107027513/200626225-d66ec201-7c15-4e19-8bc9-8691dd487fbb.png)


![image](https://user-images.githubusercontent.com/107027513/200626552-7d4ed8f7-4ef9-4f5e-af53-046527d3208d.png)


![image](https://user-images.githubusercontent.com/107027513/200627129-165dfc78-9f33-4ca0-bfce-23432b656727.png)




![image](https://user-images.githubusercontent.com/107027513/200628290-644ff511-c12e-4df6-a957-76c95cdc49a6.png)


![image](https://user-images.githubusercontent.com/107027513/200628879-5c190ab8-ee69-4e73-b242-7ca03d77e9ca.png)


![image](https://user-images.githubusercontent.com/107027513/200630365-9246fc34-8a5b-4cb3-a9ac-5e790965c0c9.png)

![image](https://user-images.githubusercontent.com/107027513/200630810-24048ddf-e569-4bec-8077-5a318c0b5a8e.png)


`Microsoft Windows [Version 10.0.19043.1889]
(c) Microsoft Corporation. All rights reserved.

(base) C:\Users\PRG6>conda install spyder=5.3.3
Collecting package metadata (current_repodata.json): done
Solving environment: done

## Package Plan ##

  environment location: C:\Users\PRG6\anaconda3

  added / updated specs:
    - spyder=5.3.3


The following packages will be downloaded:

    package                    |            build
    ---------------------------|-----------------
    glib-2.69.1                |       h5dc1a3c_1         1.6 MB
    gst-plugins-base-1.18.5    |       h9e645db_0         1.7 MB
    gstreamer-1.18.5           |       hd78058f_0         1.7 MB
    libclang-12.0.0            |default_h627e005_2        17.8 MB
    libffi-3.4.2               |       hd77b12b_4         107 KB
    libogg-1.3.5               |       h2bbff1b_1          33 KB
    libvorbis-1.3.7            |       he774522_0         202 KB
    pcre-8.45                  |       hd77b12b_0         382 KB
    ply-3.11                   |   py39haa95532_0          81 KB
    pyqt-5.15.7                |   py39hd77b12b_0         3.7 MB
    pyqt5-sip-12.11.0          |   py39hd77b12b_0          75 KB
    pyqtwebengine-5.15.7       |   py39hd77b12b_0         123 KB
    python-lsp-black-1.2.1     |   py39haa95532_0          14 KB
    python-lsp-server-1.5.0    |   py39haa95532_0         106 KB
    qt-main-5.15.2             |       he8e5bd7_7        50.0 MB
    qt-webengine-5.15.9        |       hb9a9bb5_4        48.9 MB
    qtconsole-5.3.2            |   py39haa95532_0         202 KB
    qtwebkit-5.212             |       h3ad3cdb_4        10.3 MB
    sip-6.6.2                  |   py39hd77b12b_0         434 KB
    spyder-5.3.3               |   py39haa95532_0         9.4 MB
    spyder-kernels-2.3.3       |   py39haa95532_0         110 KB
    whatthepatch-1.0.2         |   py39haa95532_0          23 KB
    ------------------------------------------------------------
                                           Total:       146.8 MB

The following NEW packages will be INSTALLED:

  glib               pkgs/main/win-64::glib-2.69.1-h5dc1a3c_1 None
  gst-plugins-base   pkgs/main/win-64::gst-plugins-base-1.18.5-h9e645db_0 None
  gstreamer          pkgs/main/win-64::gstreamer-1.18.5-hd78058f_0 None
  libclang           pkgs/main/win-64::libclang-12.0.0-default_h627e005_2 None
  libffi             pkgs/main/win-64::libffi-3.4.2-hd77b12b_4 None
  libogg             pkgs/main/win-64::libogg-1.3.5-h2bbff1b_1 None
  libvorbis          pkgs/main/win-64::libvorbis-1.3.7-he774522_0 None
  pcre               pkgs/main/win-64::pcre-8.45-hd77b12b_0 None
  ply                pkgs/main/win-64::ply-3.11-py39haa95532_0 None
  pyqt5-sip          pkgs/main/win-64::pyqt5-sip-12.11.0-py39hd77b12b_0 None
  pyqtwebengine      pkgs/main/win-64::pyqtwebengine-5.15.7-py39hd77b12b_0 None
  qt-main            pkgs/main/win-64::qt-main-5.15.2-he8e5bd7_7 None
  qt-webengine       pkgs/main/win-64::qt-webengine-5.15.9-hb9a9bb5_4 None
  qtwebkit           pkgs/main/win-64::qtwebkit-5.212-h3ad3cdb_4 None
  whatthepatch       pkgs/main/win-64::whatthepatch-1.0.2-py39haa95532_0 None

The following packages will be REMOVED:

  qt-5.9.7-vc14h73c81de_0

The following packages will be UPDATED:

  ca-certificates                     2022.07.19-haa95532_0 --> 2022.10.11-haa95532_0 None
  certifi                          2022.9.14-py39haa95532_0 --> 2022.9.24-py39haa95532_0 None
  openssl                                 1.1.1q-h2bbff1b_0 --> 1.1.1s-h2bbff1b_0 None
  pyqt                                 5.9.2-py39hd77b12b_6 --> 5.15.7-py39hd77b12b_0 None
  python-lsp-black   pkgs/main/noarch::python-lsp-black-1.~ --> pkgs/main/win-64::python-lsp-black-1.2.1-py39haa95532_0 None
  python-lsp-server  pkgs/main/noarch::python-lsp-server-1~ --> pkgs/main/win-64::python-lsp-server-1.5.0-py39haa95532_0 None
  qtconsole          pkgs/main/noarch::qtconsole-5.2.2-pyh~ --> pkgs/main/win-64::qtconsole-5.3.2-py39haa95532_0 None
  sip                                4.19.13-py39hd77b12b_0 --> 6.6.2-py39hd77b12b_0 None
  spyder                               5.2.2-py39haa95532_1 --> 5.3.3-py39haa95532_0 None
  spyder-kernels                       2.2.1-py39haa95532_0 --> 2.3.3-py39haa95532_0 None


Proceed ([y]/n)?`














