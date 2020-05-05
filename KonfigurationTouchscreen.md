Um die Unterstützung für das Touchscreen-Display auf dem Produktiv-Raspi zu erhalten: In der boot-Partition die Datei config.txt mit Administratorrechten editieren. Dabei werden folgende Einstellungen eingefügt:

    hdmi_force_hotplug=1
    enable_uart=1
    dtparam=audio=on
    max_usb_current=1
    hdmi_force_hotplug=1
    config_hdmi_boost=7
    hdmi_group=2
    hdmi_mode=1
    hdmi_mode=87
    hdmi_drive=1
    display_rotate=0
    hdmi_cvt 1024 600 60 6 0 0 0
