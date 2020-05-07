Um die Unterstützung für das Touchscreen-Display auf dem Produktiv-Raspi zu erhalten, muss die Datei config.txt in der boot-Partition editiert werden.

Dafür steht ein Script zur Verfügung, dass im incecreaminventory-backend Repository gepflegt wird. Es wird mit Administorrechten ausgeführt:

    sudo ./RaspiTourchscreenConfigTxt.sh <PfadUndNameDerConfigTxtDate>

Dadurch werden in der Datei foglende Einstellungen eingefügt:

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

Die Ursprüngliche config.txt Datei bleibt als config.txt.orig erhalten.