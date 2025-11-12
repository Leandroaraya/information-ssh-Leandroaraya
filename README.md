"# clave ssh"

## 🔑 1. Configuración de autenticación SSH al inicio se usa windows powershell

Se generó una clave SSH y se agregó a GitHub para poder conectarse sin necesidad de escribir usuario y contraseña.

### Generar clave SSH
```bash
ssh-keygen -t ed25519 -C araya.leandro@gmail.com
```
> (Se presionó **Enter** tres veces para aceptar las rutas por defecto y dejar la passphrase vacía.)

### Agregar la clave al agente SSH
 Este paso yo no lo necesite pero es otra opcion
```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

### Copiar clave pública y agregarla a GitHub
 type ~/.ssh/id_ed25519.pub  -> este te da la clave directa por la terminal de powershell
o
```bash
cat ~/.ssh/id_ed25519.pub
```
Luego se copió la clave generada y se pegó en GitHub →  
**Settings → SSH and GPG keys → New SSH key**

---

## 🧩 2. Comprobación de conexión con GitHub

Para verificar la conexión SSH se ejecutó:

```bash
ssh -T git@github.com
```

Apareció el mensaje:
```
The authenticity of host 'github.com (...)' can't be established.
Are you sure you want to continue connecting (yes/no)? 
```
Se respondió con **yes**, y Git confirmó que la autenticación fue exitosa.

---

## ☁️ 3. Vincular el repositorio local con el remoto

En GitHub se creó un nuevo repositorio vacío llamado `information-ssh-Leandroaraya`,  
y se conectó con el local usando SSH:

```bash
git remote add origin git@github.com:Leandroaraya/information-ssh-Leandroaraya.git
git push -u origin main
```

El resultado mostrado fue:
```
branch 'main' set up to track 'origin/main'
Everything up-to-date
```

✅ Esto confirmó que el repositorio local y el remoto quedaron sincronizados correctamente.

---

## 🔁 Alternativa: conexión mediante HTTPS

También se puede conectar sin configurar claves SSH, usando HTTPS:

```bash
git remote add origin https://github.com/Leandroaraya/information-ssh-Leandroaraya
git push -u origin main
```
> En este caso, Git pedirá el usuario y un **token de acceso personal** en lugar de una clave SSH.

---

## 🏁 Resultado final

- Se configuró correctamente la conexión SSH.  
- Se generó y registró la clave en GitHub.  
- Se vinculó el repositorio local con el remoto.  
- Se verificó la autenticación exitosa.  
- Se realizó el **push exitoso**, confirmando la sincronización entre ambos repositorios.  

---

🧠 *Este ejercicio permitió comprender el flujo completo para conectar Git local con GitHub usando SSH y la alternativa HTTPS.*

## CONSIDERAR QUE ESTE ARCHIVO SE GUARDA, HAY QUE HACER EL add . commit y push