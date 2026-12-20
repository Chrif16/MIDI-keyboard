# BONE PIANO

a midi piano that plugs into your computer and you're able to play any music you want by touching the copper traces on the pcb. containing an esp32 s3 and 3 customizable buttons and a potentiometer slider. and it also comes equipped with a screen that visualizes your note playing in waveform. its also skeleton themed because of the halloween season.
this is a part of hackclub's half life event in which i got help in starting out with a guide.<img width="1920" height="632" alt="keybord modified" src="https://github.com/user-attachments/assets/057520e2-49b2-4564-a7a3-96dea99ab6e8" />
<img width="1920" height="632" alt="keybord2 0" src="https://github.com/user-attachments/assets/188a73e2-dc5b-48b6-8d2b-e8eefb31f7d7" />
<img width="3508" height="4960" alt="zine bone" src="https://github.com/user-attachments/assets/3b085b28-a5af-4482-9522-e09f257ad4af" />


# Schematics
the micro controller used is a waveshare esp32 s3 zero because it has more gpio pins than the c3 which was my first choice but then as the components increased i found myself having to cut a bunch of features i waanted to have but i couldnt fit it all into my board, the display is a standart 0.96 inch oled
<img width="1142" height="738" alt="image" src="https://github.com/user-attachments/assets/8eac9f64-53db-4a6c-9418-35796942b353" />

# pcb
the main gimmick with this build is the capacitive touch keys that are made of copper so when your body(that can pass current) touches it, it can detect which button was pressed <img width="685" height="676" alt="image" src="https://github.com/user-attachments/assets/0adf872c-9cac-4903-ba64-609ff74d6f0b" />



# 3D model
the case isnt really necessary but if you want to protect the pcb you can use it i guess, but regrdless i thing it came out looking great unfortunately i didnt have enough time to make it halloween themed too
<img width="1586" height="691" alt="image" src="https://github.com/user-attachments/assets/dcb84483-4a91-4ea7-8a12-27303b59d263" />
<img width="1917" height="762" alt="image" src="https://github.com/user-attachments/assets/41133cbb-6348-4a62-9020-316836d54717" />


# firmware
i used the kmk firmware like the guide recommended and i definetly learned something new with how these type of projects work
<img width="827" height="376" alt="image" src="https://github.com/user-attachments/assets/88c58b80-48ee-4939-a6a8-59bf0f5fb210" />



the challenge with this part of the project was trying to incorporate all of the input devices at the same time, and also definetly trying to understand how to use kmk was a real pain, and also also making the script that makes the waveform was tough

# BOM
|number of parts|part                           |link                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |price |
|---------------|-------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------|
|1              |waveshare esp32 s3 zero        |https://www.aliexpress.us/item/3256806776731157.html?spm=a2g0o.productlist.main.15.482a56e3AFkoUe&algo_pvid=272920cd-6205-4073-8e20-afeb743c3d61&algo_exp_id=272920cd-6205-4073-8e20-afeb743c3d61-14&pdp_ext_f=%7B%22order%22%3A%22953%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&pdp_npi=6%40dis%21USD%2155.12%2149.96%21%21%2155.12%2149.96%21%402103274a17929683436936034e0dba%2112000051721448210%21sea%21US%210%21ABX%211%210%21n_tag%3A-29910%3Bd%3A3c3ee12f%3Bm03_new_user%3A-29895%3BpisId%3A5000000218152484&curPageLogUid=C42bl997dEIB&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005006963045909%7C_p_origin_prod%3A|$4.29 |
|1              |Bourns Slide Potentiometers    |https://www.aliexpress.us/item/3256809451173049.html?spm=a2g0o.detail.0.0.4ae7UuB2UuB2Zy&mp=1&pdp_npi=6%40dis%21USD%21USD+2.58%21USD+2.32%21%21USD+2.32%21%21%21%400b15841617929692304533667e102c%2112000049717901325%21ct%21US%21-1%21%211%210%21&gatewayAdapt=glo2usa                                                                                                                                                                                                                                                                                                                                                                                           |$2.58 |
|1              |0.96 inch oled display         |https://www.aliexpress.us/item/3256806795691296.html?spm=a2g0o.productlist.main.9.27e74926l4ebKm&algo_pvid=fd58b686-06b4-4867-bf45-206dadc1584d&algo_exp_id=fd58b686-06b4-4867-bf45-206dadc1584d-8&pdp_ext_f=%7B%22order%22%3A%2233%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&pdp_npi=6%40dis%21USD%214.82%211.09%21%21%2132.01%217.28%21%402103128817929689347392562e0d77%2112000038930846105%21sea%21US%210%21ABX%211%210%21n_tag%3A-29910%3Bd%3A3c3ee12f%3Bm03_new_user%3A-29895%3BpisId%3A5000000218152484&curPageLogUid=JsZNF58BaPaz&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005006982006048%7C_p_origin_prod%3A      |$5    |
|3              |Kailh Choc Low-Profile Switches|https://www.aliexpress.us/item/3256812653947991.html?spm=a2g0o.productlist.0.0.35d43c5fJWn5m3&mp=1&pdp_npi=6%40dis%21USD%21USD+4.36%21USD+4.36%21%21USD+4.36%21%21%21%400b15841617929692238543568e102c%2112000059499320560%21ct%21US%21-1%21%211%210%21&gatewayAdapt=glo2usa                                                                                                                                                                                                                                                                                                                                                                                      |$4.36 |
|5              |pcb                            |jlcpcb                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |$4    |
|1              |3d printing                    |asduprint3d.com                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |$3    |
|               |total                          |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |$23.23|

# How to build:
flash your microcontroller with the .bin file in the firmware first, then upload the rest of the files on the drive that shows up on your computer then solder all the compontnents in their place. then and only then do you put on your 3d printed case and screw the back of it in place and then enjoy your very own skeleton guitar.

# zine

<img width="3508" height="4960" alt="zine bone" src="https://github.com/user-attachments/assets/c9c09588-9bca-4a7c-a6b3-abb624acaafa" />

