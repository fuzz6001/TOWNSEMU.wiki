v20230420

# -HELP,-H,-?
  Print Help.
# -SCALE X
  Screen scaling X percent.
# -AUTOSCALE
  Auto scaleing screen to match the window size.
# -MAXIMIZE
  Maximize the window on start up
# -FULLSCREEN
  Fullscreen on start up
# -HIGHRES
  Enable High Resolution CRTC (default)
# -HIGHFIDELITY
# -HIGHFIDELITYCPU
  Use high-fidelity CPU core.  Needed to run Windows 3.1.
  High-fidelity CPU core does more exception handling than
  the default CPU core for running Windows 3.1, however,
  it runs slower.
  The machine-state file saved from the default-fidelity CPU core
  may crash if loaded to the high-fidelity CPU core, or vise-versa.
# -LOWRES
  Disable High Resolution CRTC
# -PAUSE
  Machine state is PAUSE on start up.
# -SHAREDDIR path
# -SHAREDIR path
  Directory visible in the VM via VNDRV.
# -DEBUG,-DEBUGGER
  Start the machine with debugger enabled.
# -COPYFILE src dst
  Copy a file before starting the VM.
  Used for auto testing.
# -UNITTEST
  Let it run automatically to the end without taking control commands.
# -FREQ frequency_in_MHz
  Specify CPU frequency in Megahertz.
# -SLOWMODEFREQ frequency_in_MHz
  Specify CPU frequency when set to SLOW mode in Megahertz.
  Some FM TOWNS models (confirmed 2F) sets machine in SLOW mode
  in the boot ROM.
# -USEFPU / -DONTUSEFPU
  Use or do not use floating-point unit.
# -MEMSIZE memory_size_in_MB
  Specify main RAM size in mega bytes.  Max 64.
# -NOWAIT
  VM never waits for real time when VM time runs ahead of the real time.
# -YESWAIT
  VM always waits for real time when VM time runs ahead of the real time.
# -NOWAITBOOT
  No wait during the memory test, and then VM waits for real time when
  VM time runs ahead of the real time.
# -NOCATCHUPREALTIME
  By default, when VM lags behind the real time, the VM timer is fast-forwarded to catch
  up with the real time.  This will play YM2612 BGMs roughly correct timing.
  However, it may break time-sensitive applications.  Like ChaseHQ flickers.
  To prevent such break down, this option will prevent VM timer from fast-forwarded
  when VM lags.  In return, the execution may become slower.
# -ALIAS aliasLabel filename
  Define file-name alias.  Alias can later be used as a parameter to FDxLOAD, TAPELOAD commands.
  eg. You can use -ALIAS DISKA "full-path-to-game-diskA" to ease disk swap from command.
# -CMOS filename
  Specify CMOS (BIOS settings) file.  If you specify this option,
  CMOS settings will be saved automatically when closing the program.
# -KEYBOARD mode
  Select keyboard mode.  mode can be one of:
    DIRECT  <- Direct mode.
    TRANS1  <- Translation mode 1.  Physical ESC will make virtual ESC and BREAK.
    TRANS2  <- Translation mode 2.  Physical ESC will make virtual ESC.
    TRANS3  <- Translation mode 3.  Physical ESC will make virtual BREAK.
# -KEYMAP filename
  Load Key-Mapping file.
# -DONTAUTOSAVECMOS
  This option will prevent VM from saving CMOS file on exit.
# -ZEROCMOS
# -RESETCMOS
  Zero-clear CMOS on boot.
# -FDPATH path
  Floppy-Disk Image Search Path.
  Repeat -FDPATH path1 -FDPATH path2 ... to specify multipl paths.
# -FD0 filename
  Floppy disk image file name for Drive A.
# -FD1 filename
  Floppy disk image file name for Drive B.
# -FD0WP,-FD1WP
  Write protect floppy disk.
# -FD0UP,-FD1UP
  Write un-protect floppy disk.
# -CD image-file-name
  CD-ROM image file name for the internal drive. ISO or CUE.
# -CDPATH path
  CD-ROM Image Search Path.
  Repeat -CDPATH path1 -CDPATH path2 ... to specify multipl paths.
# -CDSPEED N
  Set CD speed.  CD speed will be set to Nx.
# -ICM image-file-name
  IC Memory Card image file name.
# -JEIDA4 image-file-name
  IC Memory Card image file name.  Opened as JEIDA4 (PCMCIA).
# -ICMWP
# -JEIDA4WP
  Write protect memory card.
# -GAMEPORT0 KEY|PHYSx|ANAx|NONE
# -GAMEPORT1 KEY|PHYSx|ANAx|NONE
  Specify game-port emulation.  By keyboard (Arrow,Z,X,A,S), or physical gamepad.
  PHYS0,PHYS1,PHYS2,PHYS3 use physical game pad direction button (or hat switch) as up/down/left/right.
  PHYS0CAPCOM,PHYS1CAPCOM,PHYS2CAPCOM,PHYS3CAPCOM use physcal game pad as CAPCOM CPSF Joystick.
  ANA0,ANA1,ANA2,ANA3 use physical game pad analog stick as up/down/left/right.
  KEYMOUSE use arrow keys and ZX keys for mouse cursor and buttons.
  NUMPADMOUSE use NUMPAD number keys and /* keys for mouse cursor and buttons.
  PHYS0MOUSE,PHYS1MOUSE,PHYS2MOUSE,PHYS3MOUSE use physical game pad digital axis for mouse.
  ANA0MOUSE,ANA1MOUSE,ANA2MOUSE,ANA3MOUSE use physical game pad analog axis for mouse.
# -BUTTONHOLDTIME0 0|1 time_in_millisec
# -BUTTONHOLDTIME1 0|1 time_in_millisec
  In some games, when you click on a menu or a button, you end up selecting the next menu
  or the button that happens to appear in the next options.  Daikoukai Jidai (KOEI)
  is virtually unplayable.  Super Daisenryaku keeps scrolling to the end when you want
  to scroll only by one screen width.  You really had to press the button and release
  immediately.  How patient we were!
  It is due to the bad programming.  When the program reads button state as DOWN, it must
  wait until the state changes to UP before making a next selection.  But, we cannot go
  in to all of the programs and write patches.  Instead, this option let you limit
  maximum time that the button is sent as DOWN to the virtual machine even when
  you keep it down for 100 seconds.
# -FLIGHTMOUSE physIdx cx cy wid hei zeroZoneInPercent
  Wing Commander and Strike Commander series let you control your fighter by mouse.
  This option virtually move mouse coordinate by physical joystick so that you can
  control your fighter easier.
  Recommended (assuming your joystick is joystick #0):
    Wing Commander 2   -FLIGHTMOUSE 0 320 135 400 300 3
    Strike Commander   -FLIGHTMOUSE 0 320 200 400 300 3
  (Joystick ID, button ID starts with 0)
# -VIRTKEY townsKey gamePadPhysicalId button
  Assign a virtual key to a gamepad button.
# -FLIGHTSTICK physIdx zeroZoneInPercent
  Joystick assignment to be used with CYBERSTICK.
  Difference from -FLIGHTMOUSE is the setting is applied to the CYBERSTICK.
  Has no effect if CYBERSTICK is not connected to the game port.
# -FLIGHTTHR physicalId axis
  Assign a joystick analog axis for throttle integration.
  Throttle integration is available for:
    Strike Commander, Strike Commander Plus, Wing Commander, Wing Commander 2,
    Fujitsu Air Warrior V2.1 L10
  Must be used together with -APP options.
  Cycle throttle all the way forward and backward when start a mission to enable this feature.
# -STCMTHR physicalId axis
  Same as -FLIGHTTHR
# -WCTHR  physicalId axis
  Same as -FLIGHTTHR
# -HD0 image-file-name
  Hard-disk image file name.  Can be -HDx (0<=x<=6)
# -SCSICD0 image-file-name
  SCSI CD-ROM image file name.  Can be -SCSICDx (0<=x<=6)
# -SYM filename
  Specify symbol file name.
# -EVTLOG filename
  Load and play-back event log.
# -HOST2VM hostFileName vmFileName
  Schedule Host to VM file transfer.
  File will be transferred when FTCLIENT.EXP is running.
# -PRETEND386DX
  With this option, VM will report CPU as 386DX from I/O port 0030H.
  DOS-Extender that comes with Towns OS V2.1L10 checks the CPU and
  blocks if the CPU is not 386DX nor 386SX.  That is probably why
  we see many software titles running on Towns OS V2.1L10B, but
  not with V2.1L10.  This option is to start Towns OS V2.1L10-based
  titles such as Free Software Collection 4 Disc B
# -MOUSEINTEGSPD speed
  Set mouse-integration speed.  If mouse jumps around, you can try setting lower value.
  Minimum is 32, and maximum is 256.  Default is 256 (fastest).
# -MOUSEINTEGVRAMOFFSET 1/0
  1 for consider VRAM offset, or 0 for do not consider VRAM offset in mouse integration.
# -MOUSERANGE minX minY maxX maxY
  Specify the range of the mouse cursor location in 1X scale.
   Default is 0 0 1023 767.
# -APP title
  Use application-specific customization.
  For the list of applications, start this program with
   only -APP option.
# -GENFD filename.bin size_in_KB
  Create a new floppy image.  size_in_KB must be 1232, 1440, 640, or 720.
# -GENHD filename.bin size_in_MB
  Create a new harddisk image.
# -FMVOL volume
# -PCMVOL volume
  Specify FM/PCM volume.  Volume will be rounded to 0 to 8192.
# -DAMPERWIRELINE
  Render damper-wire line to make you feel nostalgic.
# -TOWNSTYPE
  Specify FM TOWNS type.  Can be one of:
    MODEL2 2F 20F UX CX UG HG HR UR MA MX ME MF HC
  It affects the return value from I/O 0030H.
  Also selection of UX and UG (386SX models) will affect memory mappings.
# -FORCEQUITONPOFF
  Use exit(0) to exit the program on power off.
# -LOADSTATE stateFName.TState
  Load specified state file on start-up.
# -QUICKSSDIR dir
  Specify quick screen shot directory.
# -SSCROP x0 y0 wid hei
  Crop screen shot.
# -HOSTSHORTCUT hostKey ctrl shift "command"
  Assign host short cut key (hot key).
# -QUICKSTATESAVE filename
  Specify quick state save/load file name.
# -PAUSEKEY keyLabel
  Specify a hot key for pause/resume.  Default is SCROLLLOCK
