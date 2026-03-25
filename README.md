# Resoluci-n-M-quina-VSFTPD

Iniciamos nuestra máquina vulnerable

<img width="1920" height="1140" alt="Captura de pantalla 2026-03-22 214839" src="https://github.com/user-attachments/assets/2e708a4e-cd29-495c-b2bc-561cefebcfdc" />

# Reconocimiento

Reaizamos un escaneo de puertos utilizando la herramienta **nmap**, y como podemos observar la maquina nosmuestra el puerto 6200 abierto solamente

<img width="1920" height="1140" alt="Captura de pantalla 2026-03-22 215149" src="https://github.com/user-attachments/assets/1dbc15e6-b6a4-497a-b53f-354e3368f180" />

Investigamos un poco sobre el servicio que nos aparecia en dicho puerto y obtuvimos información sobre el servicio, pero seguimos sin obtener nada que pueda ayudarnos a resolver la maquina

<img width="1920" height="1140" alt="Captura de pantalla 2026-03-24 211433" src="https://github.com/user-attachments/assets/707c815a-90cb-45d5-8e43-4e6d42e98cb9" />

Pasado un par de minutos pedimos nuevamente a nmap hacer un escaneo y para nuestra sorpresa nos aparecio el puerto 21 corriendo una version vsftpd 2.0.8, la cual nos dice al final que podemos acceder al servicio utilizando el usuario **Anonymous**

<img width="1920" height="1140" alt="Captura de pantalla 2026-03-22 221336" src="https://github.com/user-attachments/assets/e7870f16-60dd-4ffa-8b4d-dfad5c81c4c0" />

Procedimos a ingresar al servicio 

<img width="1920" height="1140" alt="Captura de pantalla 2026-03-22 222317" src="https://github.com/user-attachments/assets/7eee0d14-98a4-4a1a-b480-9bc97040c6db" />

Intentamos listar los archivos buscando información util pero no obtuvimos nada que nos funcionara

<img width="1920" height="1140" alt="Captura de pantalla 2026-03-22 223148" src="https://github.com/user-attachments/assets/2dfde6a7-e3d4-4204-b9b8-01ca0d8ad2de" />

En vista de que no pudimos obtener lo que buscamos de sta manera procedimos a utilizar nuestra herramienta amiga msfconsole a ver si nos iba mejor, en el cual encontramos un exploit para la version 2.3.4

<img width="1920" height="1140" alt="Captura de pantalla 2026-03-22 223328" src="https://github.com/user-attachments/assets/43991ec4-eacb-4b7c-a465-e0b6b87c1c7d" />

# EXPLOTACIÓN 

Procedimos a la configuración de los parametros que nos pedia la aplicación, y le pusimos el el puerto de la maquina escucha el puerto 21

<img width="1920" height="1140" alt="Captura de pantalla 2026-03-22 223501" src="https://github.com/user-attachments/assets/7784e6d4-5861-4569-bc99-a34160353787" />

Posterior a esto pusimos nuestro kali en modo escucha utilizando el puerto 6200 ya que el exploit hace la conección mediante este puerto a la maquina escucha, le dimos la opcion run en el msfconsole y buscamos nuestgro kali en escucha y nos percatamos que tuvimos acceso a la maquina mediante la reverse shell que habiamos configurado en el msfconsole

<img width="1920" height="1140" alt="Captura de pantalla 2026-03-22 224023" src="https://github.com/user-attachments/assets/ba347aaa-f764-4ca4-979c-47e9842a056f" />
PD. olvide tomar la captura de la sesión creada en el msfconsole

Una vez obtuvimos acceso a la maquina buscamos el id y usamos el comando whoami para saber que usuario eramos en la sesion, y nos percatamos que obtuvimos acceso como root

<img width="1920" height="1140" alt="Captura de pantalla 2026-03-22 225417" src="https://github.com/user-attachments/assets/627c6580-3191-4e6d-8837-8d48cb485acc" />

# Resultados 

Procedimos a listar los archivos y ncontramos la flag.txt

<img width="1920" height="1140" alt="Captura de pantalla 2026-03-22 225444" src="https://github.com/user-attachments/assets/45a1b964-969e-43ca-a15f-805384815308" />

<img width="1920" height="1140" alt="Captura de pantalla 2026-03-22 225503" src="https://github.com/user-attachments/assets/a4a695e4-291f-4d1d-9ac1-99a488774fce" />


Y de esta manera explotamos la maquina

<img width="1920" height="1140" alt="Captura de pantalla 2026-03-22 225535" src="https://github.com/user-attachments/assets/c3eece62-319a-41e2-a945-5a00c2a1b9da" />

