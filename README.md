opkg update
opkg install kmod-iwlwifi

opkg install iwlwifi-firmware-iwlwifi-8265


opkg install wpad-basic-mbedtls --force-depends

/etc/init.d/network restart



网络 → 无线 → 找到 AdminWrt 这个 AP → 编辑 → 常规设置里有个"网络"选项，确认它选的是 lan（如果显示"未指定"或者其他名字，改成 lan 保存应用即可）。

<img width="1114" height="650" alt="image" src="https://github.com/user-attachments/assets/31e2be9c-2f6d-420e-ab09-03f503faaece" />
<img width="1078" height="400" alt="image" src="https://github.com/user-attachments/assets/f7f2e0bd-bc42-4f6f-b655-d6bf813423bf" />

<img width="940" height="981" alt="image" src="https://github.com/user-attachments/assets/a36e4f27-7088-4aad-90d3-983ac92469be" />
<img width="954" height="1026" alt="image" src="https://github.com/user-attachments/assets/9320f84c-c3af-4b84-80f4-5180327d612a" />
