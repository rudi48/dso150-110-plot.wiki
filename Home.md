<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><div class="table-of-contents">
<p>Inhaltsverzeichnis</p>
<ol>
<li><a href="#JYE_Tech_DSO150">JYE Tech DSO150</a>
<ol>
<li><a href="#Specifications">Specifications</a></li>
<li><a href="#Modifications">Modifications</a>
<ol>
<li><a href="#Rechargeable_Battery_Pack">Rechargeable Battery Pack</a></li>
<li><a href="#USB_-_UART_Converter">USB - UART Converter</a></li>
<li><a href="#Jumpers">Jumpers</a></li>
</ol></li>
<li><a href="#Firmware_Mod">Firmware Mod</a>
<ol>
<li><a href="#Re-Programming_DSO150">Re-Programming DSO150</a></li>
</ol></li>
<li><a href="#Waveform_Visualization">Waveform Visualization</a>
<ol>
<li><a href="#GNUplot_cross_platform">GNUplot cross platform</a></li>
<li><a href="#Python_cross_platform">Python cross platform</a></li>
<li><a href="#JYE_Firmware_113-15001-111">JYE Firmware 113-15001-111</a></li>
</ol></li>
<li><a href="#Links">Links</a></li>
<li><a href="#Contact_Email">Contact Email</a></li>
<li><a href="#Liste_der_Seiten_in_dieser_category:">Liste der Seiten in dieser category:</a></li>
</ol></li>
</ol>
</div></td>
</tr>
</tbody>
</table>

<span id="line-5" class="anchor"></span>

JYE Tech DSO150
---------------

<span id="line-6" class="anchor"></span>

There is now (Sept. 2017) a low cost (18 EUR) **Digital Storage
Oscilloscope** (DSO shell) from company
<a href="http://www.jyetech.com/Products/LcdScope/e150.php" class="http">JYE Tech</a>
available, e.g.
<a href="https://www.banggood.com/Orignal-JYE-Tech-DS0150-15001K-DSO-SHELL-DIY-Digital-Oscilloscope-Kit-With-Housing-p-1093865.html?rmmds=search&amp;cur_warehouse=CN" class="https">Banggood.com, product ID: 1093865</a>.
<span id="line-7" class="anchor"></span>

-   **Pros:** nearly complete soldered kit (SMD) with housing. <span
    id="line-8" class="anchor"></span>

    -   good user interface (software) <span id="line-9"
        class="anchor"></span>
    -   with extended software from
        <a href="http://www.jyetech.com/forum/viewtopic.php?f=19&amp;t=1206#p4057" class="http">toshi</a>
        with **data export**. <span id="line-10" class="anchor"></span>

    -   Since firmware 113-15001-110 **data export possibility** is also
        included. <span id="line-11" class="anchor"></span>

    -   **Portable operation** possible, with battery pack (power
        consumption 120mA @ 9V) <span id="line-12"
        class="anchor"></span>

    -   **Good documentation** - manual, schematics, firmware update
        <span id="line-13" class="anchor"></span>

    -   Use as a **time recorder** with maximum time of **100 minutes**
        on **screen** and **320 minutes** if you download the **waveform
        data**. The **Trigger point** is in the **center**. <span
        id="line-14" class="anchor"></span><span id="line-15"
        class="anchor"></span>

-   **Cons:** **Limited bandwidth** of 200 KHz. <span id="line-16"
    class="anchor"></span>

    -   **1 channel** only. <span id="line-17"
        class="anchor"></span><span id="line-18" class="anchor"></span>

<img src="JyeTechDSO150%20-%20rudiswiki9-Dateien/alert.png" title="/!\" alt="/!\" width="15" height="15" />
Since firmware **version 113-15001-110** it is necessary, to ask for an
**activation code** via Email. You need to send the **8 character code**
(board PID = PCB IDentity) which is on a **bar-code label** on the main
PCB via Email to
<a href="mailto:yjyetek@gmail.com" class="mailto">yjyetek@gmail.com</a>,
asking for the **activation code** (4 digits). After several
Power-On-Resets the software asks for the **activation code**. If you do
not enter this number, the rotary encoder will appear malfunction. <span
id="line-19" class="anchor"></span><span id="line-20"
class="anchor"></span>

<img src="JyeTechDSO150%20-%20rudiswiki9-Dateien/alert.png" title="/!\" alt="/!\" width="15" height="15" />
you can **magnify the pictures** (and download) with a **mouse click**
on it. <span id="line-21" class="anchor"></span><span id="line-22"
class="anchor"></span><span id="line-23" class="anchor"></span>

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><a href="http://www.rudiswiki.de/wiki9/JyeTechDSO150?action=AttachFile&amp;do=view&amp;target=DSO150_DSC07450.jpg" class="attachment" title="{{attachment:DSO150_DSC07450.jpg|attachment:DSO150_DSC07450.jpg|width=&quot;400&quot;}}"><img src="JyeTechDSO150%20-%20rudiswiki9-Dateien/JyeTechDSO150_003.jpg" title="attachment:DSO150_DSC07450.jpg" alt="attachment:DSO150_DSC07450.jpg" class="attachment" width="400" /></a></p></td>
</tr>
</tbody>
</table>

<span id="line-24" class="anchor"></span>

### Specifications

<span id="line-25" class="anchor"></span>

-   **Vertical**: <span id="line-26" class="anchor"></span>

    -   Number of Channel: 1 <span id="line-27" class="anchor"></span>
    -   Analog Bandwidth: 0 - 200 KHz <span id="line-28"
        class="anchor"></span>
    -   Sensitivity: 5 mV/Div - 20 V/Div <span id="line-29"
        class="anchor"></span>
    -   Sensitivity error: &lt; 5% <span id="line-30"
        class="anchor"></span>

    -   Resolution: 12-bit <span id="line-31" class="anchor"></span>
    -   Input Impedance: 1M ohm <span id="line-32"
        class="anchor"></span>
    -   Maximum Input voltage: 50 Vpk <span id="line-33"
        class="anchor"></span>
    -   Coupling: DC, AC, GND <span id="line-34" class="anchor"></span>

-   **Horizontal**: <span id="line-35" class="anchor"></span>

    -   Max Real-time Sampling Rate: 1 Msps <span id="line-36"
        class="anchor"></span>
    -   Timebase: 10 us/Div - 500 s/Div <span id="line-37"
        class="anchor"></span>
    -   Record Length: 1024 <span id="line-38" class="anchor"></span>

-   **Trigger**: <span id="line-39" class="anchor"></span>

    -   Trigger Modes: Auto, Normal, Single <span id="line-40"
        class="anchor"></span>
    -   Trigger Types: Rising/falling edge <span id="line-41"
        class="anchor"></span>
    -   Trigger Position: 1/2 of buffer size, fixed <span id="line-42"
        class="anchor"></span>

-   **Display**: <span id="line-43" class="anchor"></span>

    -   2.4-inch color TFT LCD with 320 x 240 resolution <span
        id="line-44" class="anchor"></span>

-   **Power supply**: <span id="line-45" class="anchor"></span>

    -   9V DC (8 - 10V acceptable) <span id="line-46"
        class="anchor"></span>
    -   Supply Current: 120mA @ 9V <span id="line-47"
        class="anchor"></span>

-   **Physical**: <span id="line-48" class="anchor"></span>

    -   Dimension: 115mm X 75mm X 22mm <span id="line-49"
        class="anchor"></span>
    -   Weight: 100 gram (not including cables and power supply) <span
        id="line-50" class="anchor"></span><span id="line-51"
        class="anchor"></span><span id="line-52"
        class="anchor"></span><span id="line-53" class="anchor"></span>

### Modifications

<span id="line-54" class="anchor"></span>

In order to make the DSO more useful, **three modifications** are made.
<span id="line-55" class="anchor"></span><span id="line-56"
class="anchor"></span>

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><a href="http://www.rudiswiki.de/wiki9/JyeTechDSO150?action=AttachFile&amp;do=view&amp;target=DSO150_USB-UART_DSC07467.jpg" class="attachment" title="{{attachment:DSO150_USB-UART_DSC07467.jpg|attachment:DSO150_USB-UART_DSC07467.jpg|width=&quot;400&quot;}}"><img src="JyeTechDSO150%20-%20rudiswiki9-Dateien/JyeTechDSO150.jpg" title="attachment:DSO150_USB-UART_DSC07467.jpg" alt="attachment:DSO150_USB-UART_DSC07467.jpg" class="attachment" width="400" /></a></p></td>
</tr>
</tbody>
</table>

<span id="line-57" class="anchor"></span>

#### Rechargeable Battery Pack

<span id="line-58" class="anchor"></span>

On Ebay.de you can buy a **6 x AA battery** housing (ID number
162434646097, 1.6 EUR) with **15 cm wires** and an **ON-OFF** sliding
switch. <span id="line-59" class="anchor"></span><span id="line-60"
class="anchor"></span>

To **connect** to the DSO150 you need a **DC plug** 5.5/2.1 mm (e.g.
ebay.de ID no. 152190640539, for about 10 pc. 2 EUR). <span id="line-61"
class="anchor"></span><span id="line-62" class="anchor"></span>

<img src="JyeTechDSO150%20-%20rudiswiki9-Dateien/alert.png" title="/!\" alt="/!\" width="15" height="15" />
Because of the **low voltage** (&gt;7.6 V at 50% of the capacity of NiMH
batteries) you need to short the **inverse-polarity protection diode**.
See the **picture** on the right for the **wiring**. The **voltage
regulator** 78L05 need minimum **6.7 - 7 V** for the voltage regulation.
<span id="line-63" class="anchor"></span><span id="line-64"
class="anchor"></span>

The negative voltage is made by an **ICL7660**, where 0.6 V are lost.
So, 7.6 V - 0.6 V = 7.0 V. The **79L05 regulator** need a typical
minimum of **-6.7 V to -7.0 V** for the ouput voltage of -5.0 V. <span
id="line-65" class="anchor"></span><span id="line-66"
class="anchor"></span>

So, **be careful** to do **not inverse the polarity** of the power
supply wiring. <span id="line-67" class="anchor"></span><span
id="line-68" class="anchor"></span><span id="line-69"
class="anchor"></span><span id="line-70" class="anchor"></span>

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><a href="http://www.rudiswiki.de/wiki9/JyeTechDSO150?action=AttachFile&amp;do=view&amp;target=DSO150_USB-UART_cutout_DSC07478.jpg" class="attachment" title="{{attachment:DSO150_USB-UART_cutout_DSC07478.jpg|attachment:DSO150_USB-UART_cutout_DSC07478.jpg|width=&quot;400&quot;}}"><img src="JyeTechDSO150%20-%20rudiswiki9-Dateien/JyeTechDSO150_002.jpg" title="attachment:DSO150_USB-UART_cutout_DSC07478.jpg" alt="attachment:DSO150_USB-UART_cutout_DSC07478.jpg" class="attachment" width="400" /></a></p></td>
</tr>
</tbody>
</table>

<span id="line-71" class="anchor"></span>

#### USB - UART Converter

<span id="line-72" class="anchor"></span>

In order to allow a **firmware update**, or to capture **waveform data**
via **USB connection** (needs toshi firmware 60B), you need to adopt an
**USB-UART converter**. Fortunately you get on ebay.de (ID no.
381765079624) a little module which just fits into the DSO150
**housing**, and has on the data lines the necessary **3.3 V level**.
The USB plug is **micro USB**. <span id="line-73"
class="anchor"></span><span id="line-74" class="anchor"></span>

For the **connection** have a look at file
**DSO150\_HowToUpgradeFirmware.pdf** from JYE Tech. <span id="line-75"
class="anchor"></span><span id="line-76" class="anchor"></span>

For **mechanical fixation** on the **logic board** I used **hot glue**,
see the **picture** on the right. <span id="line-77"
class="anchor"></span><span id="line-78" class="anchor"></span>

You also need to make a **cutout** in the lower part of the **housing**
for the **Micro-USB plug**. <span id="line-79"
class="anchor"></span><span id="line-80" class="anchor"></span><span
id="line-81" class="anchor"></span><span id="line-82"
class="anchor"></span>

#### Jumpers

<span id="line-83" class="anchor"></span>

In order to make the **firmware update** easier, the **solder jumpers J1
and J2** are routed with wires to **2mm spacing posts**, see the
**picture** on the right. I am using **wire-wrap wires**, because they
are thin and have a good isolation. <span id="line-84"
class="anchor"></span><span id="line-85" class="anchor"></span>

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><a href="http://www.rudiswiki.de/wiki9/JyeTechDSO150?action=AttachFile&amp;do=view&amp;target=DSO150_jumper_DSC07463.jpg" class="attachment" title="{{attachment:DSO150_jumper_DSC07463.jpg|attachment:DSO150_jumper_DSC07463.jpg|width=&quot;400&quot;}}"><img src="JyeTechDSO150%20-%20rudiswiki9-Dateien/JyeTechDSO150_004.jpg" title="attachment:DSO150_jumper_DSC07463.jpg" alt="attachment:DSO150_jumper_DSC07463.jpg" class="attachment" width="400" /></a></p></td>
</tr>
</tbody>
</table>

<span id="line-86" class="anchor"></span>

I have mounted the posts with **hot glue** to the board. <span
id="line-87" class="anchor"></span><span id="line-88"
class="anchor"></span>

<img src="JyeTechDSO150%20-%20rudiswiki9-Dateien/alert.png" title="/!\" alt="/!\" width="15" height="15" />
Take care about the **position**, if you place the posts more to the
right, the **electrolyte capacitors** of the **analog board** are in the
way. <span id="line-89" class="anchor"></span><span id="line-90"
class="anchor"></span><span id="line-91" class="anchor"></span>

I have bought several units, unfortunately one of them could **not** be
programmed (flashed). <span id="line-92" class="anchor"></span><span
id="line-93" class="anchor"></span><span id="line-94"
class="anchor"></span>

For programming I used the freeware program
<a href="https://sourceforge.net/projects/stm32flash/" class="https">stm32flash</a>
and used it under **Mac OS** and **Ubuntu 1604**. <span id="line-95"
class="anchor"></span><span id="line-96" class="anchor"></span>

For **installing** the program, see the next chapter. <span id="line-97"
class="anchor"></span><span id="line-98" class="anchor"></span><span
id="line-99" class="anchor"></span>

### Firmware Mod

<span id="line-100" class="anchor"></span>

A nice guy provides an extended **firmware 60B**. You can download the
<a href="http://www.jyetech.com/forum/viewtopic.php?f=19&amp;t=1206#p4057" class="http">software from toshi</a>
with source code (archiv 113-15011-60B.zip). The benefits are: <span
id="line-101" class="anchor"></span>

-   Show the **trigger voltage** in the **lower right corner** of the
    screen. <span id="line-102" class="anchor"></span>

-   Allow a **waveform data** export via **USB port**: <span
    id="line-103" class="anchor"></span>

    -   **UART parameters**: 38400 baud, 8N1 <span id="line-104"
        class="anchor"></span>

    -   The telegram is coded in **ASCII** and with **Return + Line
        Feed** at the line end. <span id="line-105"
        class="anchor"></span>

    -   1st line has the **time interval** in **seconds**. <span
        id="line-106" class="anchor"></span>

    -   1024 lines with the **waveform data** in **volt**. <span
        id="line-107" class="anchor"></span><span id="line-108"
        class="anchor"></span>

-   Since JYE firmware 113-15001-110 **data export possibility** is also
    included. <span id="line-109" class="anchor"></span><span
    id="line-110" class="anchor"></span><span id="line-111"
    class="anchor"></span>

#### Re-Programming DSO150

<span id="line-112" class="anchor"></span>

I have bought three units, unfortunately one of them could **not** be
programmed (flashed). <span id="line-113" class="anchor"></span><span
id="line-114" class="anchor"></span>

The **Re-Programming** under **Windows** is described in the file
**DSO150\_HowToUpgradeFirmware.pdf** from JYE Tech. <span id="line-115"
class="anchor"></span><span id="line-116" class="anchor"></span>

For programming I used the freeware program
<a href="https://sourceforge.net/projects/stm32flash/" class="https">stm32flash</a>
and used it under **Mac OS** and **Ubuntu 1604**. <span id="line-117"
class="anchor"></span>

-   **Install under Mac OS**: Download the source archiv
    <a href="https://sourceforge.net/projects/stm32flash/files/?source=navbar" class="https">stm32flash-0.5.tar.gz</a>
    <span id="line-118" class="anchor"></span>

<span id="line-119" class="anchor"></span><span id="line-120"
class="anchor"></span><span id="line-121" class="anchor"></span><span
id="line-122" class="anchor"></span><span id="line-123"
class="anchor"></span><span id="line-124" class="anchor"></span><span
id="line-125" class="anchor"></span><span id="line-126"
class="anchor"></span><span id="line-127" class="anchor"></span><span
id="line-128" class="anchor"></span><span id="line-129"
class="anchor"></span><span id="line-130" class="anchor"></span>

    # Prerequisites MacOS: Program Xcode (App Store)
    # Unpack archiv with mouse double click on the file stm32flash-0.5.tar.gz
    $ cd stm32flash
    $ make
    ...
    $ sudo make install
    ...
    install -d /usr/local/bin
    install -m 755 stm32flash /usr/local/bin
    install -d /usr/local/share/man/man1
    install -m 644 stm32flash.1 /usr/local/share/man/man1

<span id="line-131" class="anchor"></span><span id="line-132"
class="anchor"></span>

<img src="JyeTechDSO150%20-%20rudiswiki9-Dateien/alert.png" title="/!\" alt="/!\" width="15" height="15" />
In order to use the **USB - UART converter** under **Mac OS** you need
to install a **driver** from the manufacturer of the chip. <span
id="line-133" class="anchor"></span>For the recommended chip **CP2102**
it can be found at this
<a href="https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers" class="https">Link</a>
<span id="line-134" class="anchor"></span><span id="line-135"
class="anchor"></span>

-   **Install under Ubuntu 1604**: Download the source code and compile
    it. <span id="line-136" class="anchor"></span>

The **CP2102 driver** is already on board. <span id="line-137"
class="anchor"></span><span id="line-138" class="anchor"></span>

The **Re-Programming** under **Linux** is explained in detail:
<a href="http://www.jyetech.com/forum/viewtopic.php?f=19&amp;t=1224" class="http">Step by Step: How to flash firmware from Linux</a>.
This must be done in the **terminal**. <span id="line-139"
class="anchor"></span><span id="line-140" class="anchor"></span>

-   The **DSO150** is connected via **Micro USB** cable with the **PC**.
    <span id="line-141" class="anchor"></span>

<span id="line-142" class="anchor"></span><span id="line-143"
class="anchor"></span><span id="line-144" class="anchor"></span><span
id="line-145" class="anchor"></span><span id="line-146"
class="anchor"></span><span id="line-147" class="anchor"></span><span
id="line-148" class="anchor"></span><span id="line-149"
class="anchor"></span><span id="line-150" class="anchor"></span><span
id="line-151" class="anchor"></span><span id="line-152"
class="anchor"></span><span id="line-153" class="anchor"></span><span
id="line-154" class="anchor"></span><span id="line-155"
class="anchor"></span><span id="line-156" class="anchor"></span><span
id="line-157" class="anchor"></span><span id="line-158"
class="anchor"></span><span id="line-159" class="anchor"></span><span
id="line-160" class="anchor"></span>

    # see if USB-UART (serial) converter is online.
    # Ubuntu
    $ ls /dev/ttyU*    
    /dev/ttyUSB0

    # Mac OS
    $ ls /dev/cu.SL*
    /dev/cu.SLAB_USBtoUART

    # If you see this, you are connected

    # If there is an error you will see:
    stm32flash 0.5

    http://stm32flash.sourceforge.net/

    Interface serial_posix: 115200 8E1
    Failed to init device. # look for the jumpers J1,J2 and the Serial interface wiring

<span id="line-161" class="anchor"></span><span id="line-162"
class="anchor"></span><span id="line-163" class="anchor"></span>

-   **Read the CPU info** to make sure the hardware works: <span
    id="line-164" class="anchor"></span>

<span id="line-165" class="anchor"></span><span id="line-166"
class="anchor"></span><span id="line-167" class="anchor"></span><span
id="line-168" class="anchor"></span><span id="line-169"
class="anchor"></span><span id="line-170" class="anchor"></span><span
id="line-171" class="anchor"></span><span id="line-172"
class="anchor"></span><span id="line-173" class="anchor"></span><span
id="line-174" class="anchor"></span><span id="line-175"
class="anchor"></span><span id="line-176" class="anchor"></span><span
id="line-177" class="anchor"></span><span id="line-178"
class="anchor"></span><span id="line-179" class="anchor"></span><span
id="line-180" class="anchor"></span><span id="line-181"
class="anchor"></span><span id="line-182" class="anchor"></span>

    # Read STM32 Info:
    $ stm32flash -b 115200 /dev/cu.SLAB_USBtoUART  # Mac OS
    or
    $ stm32flash -b 115200 /dev/ttyUSB0            # Ubuntu 1604
    tm32flash 0.5
    http://stm32flash.sourceforge.net/
    Interface serial_posix: 115200 8E1
    Version      : 0x22
    Option 1     : 0x00
    Option 2     : 0x00
    Device ID    : 0x0410 (STM32F10xxx Medium-density)
    - RAM        : 20KiB  (512b reserved by bootloader)
    - Flash      : 128KiB (size first sector: 4x1024)
    - Option RAM : 16b
    - System RAM : 2KiB

    # If you see this, the STM32 should be programmable.

<span id="line-183" class="anchor"></span><span id="line-184"
class="anchor"></span>

-   **unzip** archiv **113-15011-60B.zip**: you need file
    **113-15011-060B.hex**. I renamed it, to better remember the origin:
    <span id="line-185" class="anchor"></span>

<span id="line-186" class="anchor"></span><span id="line-187"
class="anchor"></span>

    $ mv 113-15011-060B.hex 113-15011-060B_toshi.hex

<span id="line-188" class="anchor"></span><span id="line-189"
class="anchor"></span>

-   **Check for the firmware**, if the folder is not the **working
    path**, change it. <span id="line-190" class="anchor"></span>

<span id="line-191" class="anchor"></span><span id="line-192"
class="anchor"></span><span id="line-193" class="anchor"></span><span
id="line-194" class="anchor"></span><span id="line-195"
class="anchor"></span><span id="line-196" class="anchor"></span>

    # change directory to the folder with the toshi software
    $ cd <folder>  # path of the unzipped archiv 113-15011-60B.zip
    $ ls
    113-15011-060B_toshi.hex
    # The file is in the working path - OK

<span id="line-197" class="anchor"></span><span id="line-198"
class="anchor"></span>

-   **Remove the Read UnProtection**, you should do it **only once**.
    <span id="line-199" class="anchor"></span>

<span id="line-200" class="anchor"></span><span id="line-201"
class="anchor"></span><span id="line-202" class="anchor"></span><span
id="line-203" class="anchor"></span><span id="line-204"
class="anchor"></span><span id="line-205" class="anchor"></span><span
id="line-206" class="anchor"></span><span id="line-207"
class="anchor"></span><span id="line-208" class="anchor"></span><span
id="line-209" class="anchor"></span><span id="line-210"
class="anchor"></span>

    # Mac OS
    $ stm32flash -b 115200 -k /dev/cu.SLAB_USBtoUART
    or
    # Ubuntu
    $ stm32flash -b 115200 -k /dev/ttyUSB0
    ....
    Read-UnProtecting flash
    Done.

    # That is OK

<span id="line-211" class="anchor"></span><span id="line-212"
class="anchor"></span>

-   **Program (flash) the STM32** <span id="line-213"
    class="anchor"></span>

<span id="line-214" class="anchor"></span><span id="line-215"
class="anchor"></span><span id="line-216" class="anchor"></span><span
id="line-217" class="anchor"></span><span id="line-218"
class="anchor"></span><span id="line-219" class="anchor"></span><span
id="line-220" class="anchor"></span><span id="line-221"
class="anchor"></span><span id="line-222" class="anchor"></span><span
id="line-223" class="anchor"></span><span id="line-224"
class="anchor"></span><span id="line-225" class="anchor"></span><span
id="line-226" class="anchor"></span><span id="line-227"
class="anchor"></span><span id="line-228" class="anchor"></span><span
id="line-229" class="anchor"></span><span id="line-230"
class="anchor"></span>

    # the flashing was made with:
    # Ubuntu 1604
    $ stm32flash -b 115200 -v -w 113-15011-060B_toshi.hex /dev/ttyUSB0
    or actual JYE firmware
    $ stm32flash -b 115200 -v -w 113-15001-111.hex /dev/ttyUSB0
    or 
    # Mac OS 10.12.6
    $ stm32flash -b 115200 -v -w 113-15011-060B_toshi.hex /dev/cu.SLAB_USBtoUART
    or actual JYE firmware
    $ stm32flash -b 115200 -v -w 113-15001-111.hex /dev/cu.SLAB_USBtoUART
    ....
    Write to memory
    Erasing memory
    Wrote and verified address 0x0800c814 (100.00%) Done.

    # That was OK

<span id="line-231" class="anchor"></span>

Next you open **Jumper J1 and J2** and apply power (8 - 12 V) to the
**DSO150**. On the **greeting screen** you should see the **firmware
version 60B**, or **111**. <span id="line-232"
class="anchor"></span><span id="line-233" class="anchor"></span><span
id="line-234" class="anchor"></span>

-   **sigrok Pulseview protocol analysis** (about 3 ms after trigger
    (falling edge)). <span id="line-235" class="anchor"></span><span
    id="line-236" class="anchor"></span>

The **analysis** of the **serial protocol** of the **STM32** is made
with the software **pulseview**, see
<a href="http://www.rudiswiki.de/wiki9/SigrokDecoder" class="http">here</a>
for more details. <span id="line-237" class="anchor"></span><span
id="line-238" class="anchor"></span>

The software
<a href="https://sigrok.org/wiki/Main_Page" class="https">sigrok</a> is
a portable, cross-platform, Free/Libre/Open-Source **signal analysis
software suite** that supports various device types (e.g. logic
analyzers, oscilloscopes, and many more). The **download page** is
<a href="https://sigrok.org/wiki/Downloads" class="https">here</a>.
<span id="line-239" class="anchor"></span><span id="line-240"
class="anchor"></span><span id="line-241" class="anchor"></span><span
id="line-242" class="anchor"></span><span id="line-243"
class="anchor"></span><span id="line-244" class="anchor"></span><span
id="line-245" class="anchor"></span><span id="line-246"
class="anchor"></span><span id="line-247" class="anchor"></span>

    TXD = PC, RXD = STM32 (DSO150), data in hexadecimal
    TxD 7F     01 FE                  00 FF
    RxD    79         79 22 00 00 79        79 0B 22 00 01 02 11 21 31 43 63 73 82 92 79
    Data                                                       
    TxD 02 FD
    RxD       79 01 04 10 79
    Data     Device ID 0x0410

<span id="line-248" class="anchor"></span><span id="line-249"
class="anchor"></span><span id="line-250" class="anchor"></span><span
id="line-251" class="anchor"></span><span id="line-252"
class="anchor"></span>

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><a href="http://www.rudiswiki.de/wiki9/JyeTechDSO150?action=AttachFile&amp;do=view&amp;target=DSO150_gnuplot_qt.png" class="attachment" title="{{attachment:DSO150_gnuplot_qt.png|attachment:DSO150_gnuplot_qt.png|width=&quot;400&quot;}}"><img src="JyeTechDSO150%20-%20rudiswiki9-Dateien/JyeTechDSO150.png" title="attachment:DSO150_gnuplot_qt.png" alt="attachment:DSO150_gnuplot_qt.png" class="attachment" width="400" /></a></p></td>
</tr>
</tbody>
</table>

<span id="line-253" class="anchor"></span>

### Waveform Visualization

<span id="line-254" class="anchor"></span>

OK, you can download the **waveform data**, but how can you
**visualize** it (see **screen shot** on the right)? The necessary steps
are: <span id="line-255" class="anchor"></span>

1.  **Capture** the **waveform data** to a **text file**. <span
    id="line-256" class="anchor"></span>

    -   Start the program first, **waiting** for the data. <span
        id="line-257" class="anchor"></span>

    -   Push the **ADJ** (toshi version) or **ADJ+V/DIV** button for the
        **start** of the **data transmission**. <span id="line-258"
        class="anchor"></span>

2.  **Convert** the **waveform data** to a **.csv** (Comma Separated
    Values) file. <span id="line-259" class="anchor"></span>

    -   Take care to **localize** the **decimal point** ("." or ",").
        <span id="line-260" class="anchor"></span>

3.  **Visualize** the **.csv** file data with the freeware program
    **GNUplot**. <span id="line-261" class="anchor"></span>

    -   Take care to include the actual **Date & Time** in the plot.
        <span id="line-262" class="anchor"></span>

I liked to use a software which is **cross platform** (Linux, Mac OS,
Windows), so I decided for the interpreter language **Python**. <span
id="line-263" class="anchor"></span><span id="line-264"
class="anchor"></span>

The five major tasks in the software are: <span id="line-265"
class="anchor"></span>

1.  **Wait** up to 60 seconds for the start of the data transmission.
    <span id="line-266" class="anchor"></span>

2.  **Read** the data into a list (in real time), then write all into a
    text file. <span id="line-267" class="anchor"></span>

3.  **Read** the data file, then calculate the **time row**, localize
    the **decimal point** and write the **.csv** file. <span
    id="line-268" class="anchor"></span>

4.  **Prepare a parameter file** for program **GNUplot**. Add **Date &
    Time**. <span id="line-269" class="anchor"></span>

5.  **Call GNUplot** with the **parameter file**. <span id="line-270"
    class="anchor"></span>

    -   The **terminal command line** looks like (toshi version): <span
        id="line-271" class="anchor"></span><span id="line-272"
        class="anchor"></span><span id="line-273"
        class="anchor"></span><span id="line-274"
        class="anchor"></span><span id="line-275"
        class="anchor"></span><span id="line-276"
        class="anchor"></span><span id="line-277" class="anchor"></span>

              $ python3 dso150_p23.py -pd
              or
              $ python dso150_p23.py -pd 
              # option -p means capture data and write a .csv file
              # option -d means plot data with program GNUplot

        <span id="line-278" class="anchor"></span>

The program **dso150\_p23.py** can be seen and downloaded
<a href="http://www.rudiswiki.de/wiki9/JyeTechDSO150?action=AttachFile&amp;do=view&amp;target=dso150_p23.py" class="attachment" title="here">here</a>.
<span id="line-279" class="anchor"></span><span id="line-280"
class="anchor"></span>

**GNUplot** shows one goody in the **lower left corner** of the plot. It
is the X-Y position of the **mouse pointer** in the **coordinate
system**, in **application values**, in this case **X=Time** and
**Y=Volt**. But this does **not** work on **Windows 7/10**. <span
id="line-281" class="anchor"></span><span id="line-282"
class="anchor"></span>

#### GNUplot cross platform

<span id="line-283" class="anchor"></span>

<a href="https://sourceforge.net/projects/gnuplot/files/gnuplot/5.2.0/" class="https">GNUplot</a>
can be installed cross platform. The best **font quality**, which works
on all platforms, can be achieved with the graphic library **QT5**. You
get more informations about the **terminal qt** on the command line:
<span id="line-284" class="anchor"></span><span id="line-285"
class="anchor"></span><span id="line-286" class="anchor"></span><span
id="line-287" class="anchor"></span><span id="line-288"
class="anchor"></span>

    $ gnuplot
    gnuplot> help terminal qt
    gnuplot> quit

<span id="line-289" class="anchor"></span>

Unfortunately finding the **usable fonts** is not so easy and very
**terminal** and **operating system** dependent. From GNUplot you can
get one hint: <span id="line-290" class="anchor"></span><span
id="line-291" class="anchor"></span><span id="line-292"
class="anchor"></span><span id="line-293" class="anchor"></span><span
id="line-294" class="anchor"></span>

    $ gnuplot
    gnuplot> show fontpath
    gnuplot> quit

<span id="line-295" class="anchor"></span>

The default **font size** in GNUplot **terminal qt** has a size of **9
points**. In Windows this is OK, but for **Linux** and **Mac OS** this
is increased to **12/14 points** for a good readability. <span
id="line-296" class="anchor"></span><span id="line-297"
class="anchor"></span>

**Installation:** <span id="line-298" class="anchor"></span><span
id="line-299" class="anchor"></span>

-   **Mac OS**: install with
    <a href="https://brew.sh/index_de.html" class="https">Homebrew</a>:
    <span id="line-300" class="anchor"></span>

<span id="line-301" class="anchor"></span><span id="line-302"
class="anchor"></span><span id="line-303" class="anchor"></span><span
id="line-304" class="anchor"></span><span id="line-305"
class="anchor"></span><span id="line-306" class="anchor"></span><span
id="line-307" class="anchor"></span><span id="line-308"
class="anchor"></span><span id="line-309" class="anchor"></span>

    $ brew update
    $ brew doctor  # check for errors

    $ brew install gnuplot --with-qt
    or
    $ brew (re)install gnuplot --with-qt  # in my case gnuplot was already installed with X11
    ==> Summary
    🍺  /usr/local/Cellar/qt/5.9.1: 9,019 files, 278.0MB

<span id="line-310" class="anchor"></span><span id="line-311"
class="anchor"></span>

-   **Ubuntu 1604**: In **Terminal** type: <span id="line-312"
    class="anchor"></span>

<span id="line-313" class="anchor"></span><span id="line-314"
class="anchor"></span>

    $ sudo apt-get install gnuplot5-qt  # version 5.0

<span id="line-315" class="anchor"></span>

-   **Windows 7/10**: Download and install file: gp520-win64-mingw.exe
    <span id="line-316" class="anchor"></span>

    -   In the **install window** set a mark on: Anwendungsverzeichnis
        dem Suchpfad PATH hinzufügen <span id="line-317"
        class="anchor"></span>

    -   In the **install window** set a mark on: add application folder
        to search PATH <span id="line-318" class="anchor"></span><span
        id="line-319" class="anchor"></span><span id="line-320"
        class="anchor"></span>

#### Python cross platform

<span id="line-321" class="anchor"></span>

<img src="JyeTechDSO150%20-%20rudiswiki9-Dateien/alert.png" title="/!\" alt="/!\" width="15" height="15" />
In order to use the **USB - UART converter** you need to install a
**driver** from the manufacturer of the chip. <span id="line-322"
class="anchor"></span>For the recommended chip **CP2102** it can be
found at this
<a href="https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers" class="https">Link</a>
<span id="line-323" class="anchor"></span><span id="line-324"
class="anchor"></span>

Today I can recommend **Python 3**. It is more comfortable than Python
2. I have tested my program partially also with Python 2.7. <span
id="line-325" class="anchor"></span>

-   **Mac OS**: Download
    <a href="https://www.python.org/ftp/python/3.6.3/python-3.6.3-macosx10.6.pkg" class="https">python-3.6.3-macosx10.6.pkg</a>
    and install it. <span id="line-326" class="anchor"></span>

    -   Install **serial port library**: in Terminal: <span
        id="line-327" class="anchor"></span><span id="line-328"
        class="anchor"></span><span id="line-329" class="anchor"></span>

              $ sudo pip3 install  pyserial

        <span id="line-330" class="anchor"></span>

-   **Ubuntu 1604**: in Terminal: <span id="line-331"
    class="anchor"></span>

    -   <span id="line-332" class="anchor"></span><span id="line-333"
        class="anchor"></span><span id="line-334"
        class="anchor"></span><span id="line-335"
        class="anchor"></span><span id="line-336" class="anchor"></span>

              $ sudo apt-get install python3

              # Serial port library
              $ sudo pip3 install pyserial

        <span id="line-337" class="anchor"></span>

-   **Windows 7/10**:
    <a href="https://www.python.org/downloads/release/python-363/" class="https">Install from here</a>,
    package: **Windows x86 executable installer** <span id="line-338"
    class="anchor"></span>

    -   Install **serial port library**: in Terminal, with **admin
        rights**: <span id="line-339" class="anchor"></span><span
        id="line-340" class="anchor"></span><span id="line-341"
        class="anchor"></span>

              $ pip3 install  pyserial

        <span id="line-342" class="anchor"></span><span id="line-343"
        class="anchor"></span><span id="line-344" class="anchor"></span>

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><a href="http://www.rudiswiki.de/wiki9/JyeTechDSO150?action=AttachFile&amp;do=view&amp;target=dso150-110-plot.png" class="attachment" title="{{attachment:dso150-110-plot.png|attachment:dso150-110-plot.png|width=&quot;600&quot;}}"><img src="JyeTechDSO150%20-%20rudiswiki9-Dateien/JyeTechDSO150_002.png" title="attachment:dso150-110-plot.png" alt="attachment:dso150-110-plot.png" class="attachment" width="600" /></a></p></td>
</tr>
</tbody>
</table>

<span id="line-345" class="anchor"></span>

#### JYE Firmware 113-15001-111

<span id="line-346" class="anchor"></span>

Since **firmware -110** it is now also possible to **send the waveform**
and **measured data**. Look
<a href="https://www.jyetech.com/Products/LcdScope/Firmwares_150.php" class="https">here for the details</a>.
<span id="line-347" class="anchor"></span><span id="line-348"
class="anchor"></span>

-   The **baud rate** of the serial port was changed to 115200bps 8N1.
    <span id="line-349" class="anchor"></span><span id="line-350"
    class="anchor"></span>

Connect the DSO150 via USB cable with the PC and start the Python
program in a **Terminal program** with: <span id="line-351"
class="anchor"></span><span id="line-352" class="anchor"></span><span
id="line-353" class="anchor"></span>

    $ dso150-110.py -dp

<span id="line-354" class="anchor"></span>

A **count down** of 60 seconds will start, visible in the **Terminal**,
waiting for the **buttons pressing**. <span id="line-355"
class="anchor"></span><span id="line-356" class="anchor"></span>

To **send waveform data** press buttons **ADJ and V/DIV**
simultaneously. The **last displayed waveform** prior to pressing the
buttons will be send. <span id="line-357" class="anchor"></span><span
id="line-358" class="anchor"></span>

In addition to the waveform some **measured and calculated data** are
send, see the **screen shot** above. <span id="line-359"
class="anchor"></span><span id="line-360" class="anchor"></span><span
id="line-361" class="anchor"></span><span id="line-362"
class="anchor"></span><span id="line-363" class="anchor"></span><span
id="line-364" class="anchor"></span><span id="line-365"
class="anchor"></span><span id="line-366" class="anchor"></span><span
id="line-367" class="anchor"></span><span id="line-368"
class="anchor"></span><span id="line-369" class="anchor"></span><span
id="line-370" class="anchor"></span><span id="line-371"
class="anchor"></span><span id="line-372" class="anchor"></span><span
id="line-373" class="anchor"></span><span id="line-374"
class="anchor"></span><span id="line-375" class="anchor"></span><span
id="line-376" class="anchor"></span><span id="line-377"
class="anchor"></span><span id="line-378" class="anchor"></span><span
id="line-379" class="anchor"></span>

    VSen,1V                - Voltage sensitvity per division
    Couple,DC              - Coupling mode, AC, DC, GND
    VPos, -3.12V           - Vertical position of the zero Volt line
    Timebase,0.5ms         - Time base in time per division
    HPos,00362             - Horizontal position offset in sample number (0..1023-320)
    TriggerMode,AUTO       - Trigger mode, Auto, Normal, Single
    TriggerSlope,Falling   - Trigger slope, Rising, Falling
    TriggerLevel,  1.13V   - Trigger Level in Voltage
    RecordLength,01024     - Record  Length in number of samples
    Vmax,  3.77V           - measured maximum voltage
    Vmin,  0.44V           - measured minimum voltage
    Vavr,  2.10V           - calculated average voltage
    Vpp,  3.28V            - calculated peak to peak voltage
    Vrms,  2.67V           - calculated Root-Mean-Square voltage
    Freq, 1.036KHz         - measured frequency
    Cycl, 0.964ms          - measured cycle time
    PW, 0.487ms            - measured pulse width
    Duty, 50.5 %           - measured duty cycle
    SampleInterval,00020us - sample interval time

<span id="line-380" class="anchor"></span><span id="line-381"
class="anchor"></span><span id="line-382" class="anchor"></span>

The program **dso150-110.py** to capture the **waveform data** and
**plot waveform and data** can be seen and
<a href="http://www.rudiswiki.de/wiki9/JyeTechDSO150?action=AttachFile&amp;do=view&amp;target=dso150-110.py" class="attachment" title="downloaded here">downloaded here</a>.
The following **command line options** can be used: <span id="line-383"
class="anchor"></span><span id="line-384" class="anchor"></span><span
id="line-385" class="anchor"></span><span id="line-386"
class="anchor"></span><span id="line-387" class="anchor"></span><span
id="line-388" class="anchor"></span><span id="line-389"
class="anchor"></span><span id="line-390" class="anchor"></span>

    -d            # capture data from DSO150 and write a .csv file
    -f <filename> # filename given, default = dso150-110-data.csv
    -g <serial port name> # define serial port name, if the default does not fit
    -p            # write file dso150_gnuplot.par and plot curve and data with GNUplot
    -t <seconds>  # serial port timeout in seconds, default = 1 s
    -v            # verbose messages for debug

<span id="line-391" class="anchor"></span><span id="line-392"
class="anchor"></span><span id="line-393" class="anchor"></span>

### Links

<span id="line-394" class="anchor"></span>

1.  <a href="http://www.jyetech.com/Products/LcdScope/e150.php" class="http">JYE Tech, DSO150</a>
    <span id="line-395" class="anchor"></span>

2.  <a href="http://doc.qt.io/qt-5/gettingstarted.html" class="http">QT5 getting started</a>
    <span id="line-396" class="anchor"></span>

3.  <a href="http://doc.qt.io/qt-5/supported-platforms.html" class="http">QT5 supported platforms</a>
    <span id="line-397" class="anchor"></span>

4.  <a href="https://github.com/michar71/Open-DSO-150/" class="https">open source firmware for JYE Tech DSO-150 / DSO-138 Digital Storage Oscilloscope</a>
    <span id="line-398" class="anchor"></span>

5.  <a href="https://github.com/ardyesp/DLO-138" class="https">open source firmware for DSO-138 O-Scope</a>
    <span id="line-399" class="anchor"></span><span id="line-400"
    class="anchor"></span><span id="line-401" class="anchor"></span>
