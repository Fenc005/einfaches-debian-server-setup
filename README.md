# Debian-Server-Setup (docker, pihole, tailscale, smb-share)

### 0. Debian boot stick erstellen und debian installieren
- [Debian](https://www.debian.org/)

### 1. Server update:
- ```apt update && apt upgrade -y```

### 2. Wichtige Tools herunterladen
1. sudo
	- installieren: `apt install sudo`
	- **kurz zu hauptpunkt 3 (3.1) wechseln**
	- und jetzt einfach über ssh zum computer verbinden und einrichtung dort fortfahren
	- ```ssh <username>@<ip-addresse>```

2. docker
	```
	# Add Docker's official GPG key:
	sudo apt update
	sudo apt install ca-certificates curl
	sudo install -m 0755 -d /etc/apt/keyrings
	sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
	sudo chmod a+r /etc/apt/keyrings/docker.asc

	# Add the repository to Apt sources:
	sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
	Types: deb
	URIs: https://download.docker.com/linux/debian
	Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
	Components: stable
	Architectures: $(dpkg --print-architecture)
	Signed-By: /etc/apt/keyrings/docker.asc
	EOF

	sudo apt update
	```

	```
	sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
	```

	```
	sudo systemctl status docker
	```

	```
	sudo systemctl start docker
	```
	
	```
	sudo docker run hello-world
	```


3. samba installieren
	- installieren: `sudo apt install samba`

4. htop (task-manager)
	- installieren: `sudo apt install htop`

### 3. user zu sudo und docker gruppe hinzufügen
3.1. sudo gruppe einrichten
- zu sudo gruppe hinzufügen: ```sudo usermod -aG sudo <username>```
- dann aus root ausloggen, mit user einloggen und testen mit ```sudo apt update```
- einmal ausloggen mit: ```exit```
- **jetzt wieder zurück zu step 2**

3.2. docker gruppe einrichten
- zu docker gruppe hinzufügen: ```sudo usermod -aG docker <username>```
- einmal ausloggen mit: ```exit```
- wieder einloggen
- testen mit: ```docker ps -a```

### 4. root user deaktivieren
- ausschalten: `sudo passwd -l root`
- überprüfen: `sudo passwd -S root`

### 5. user rechte einrichten
1. docker ordner
	- erstellen: `sudo mkdir /docker`

2. rechte einrichten
	- `id <your_user>`
	- den output überprfen (aber meistens gid=1000 und uid=1000)
	- `sudo chown -R 1000:1000 /docker`
	- `sudo chown -R 1000:1000 /mnt/storage`

### 6. samba einrichten
- smb-passwort setzen: `sudo smbpasswd -a <username>`
- share-erstellen: `sudo nano /etc/samba/smb.conf`
-  share am ende von file einfügen
	```
	[<share_name>]
	path = /path/to/share
	read only = no
	guest ok = no
	valid users = <username>
	```
- smb-neustarten: `sudo systemctl restart smbd.service`

### 7. Docker stacks einrichten
- einfach zu /docker wechseln: ```cd /docker```
- dort einen neuen ordner für den stack einrichten: ```mkdir <stack-name>```
- zu stack ordner wechseln: ```cd <stack-name>```
- dort neuen compose.yml machen: ```touch compose.yml```
- mit nano bearbeiten: ```nano compose.yml```
- speichern und starten mit: ```docker compose up -d```

### 8. Pi-hole einrichten
- insallieren: ```sudo curl -sSL https://install.pi-hole.net | bash```
- setup folgen
- passwort ändern: ```sudo pihole setpassword```
- bisschen einrichtung: 
	- settings -> local dns records -> unter local dns records -> name (domain) und ip eingeben

### 9. tailscale installieren
- installieren: `curl -fsSL https://tailscale.com/install.sh | sh`
- im tailscale admin dashboard: **key expiry** deaktivieren

## Extra setup für laptops, dass man sie zuklappen kann und bildschirm aus ist
- config öffnen:
	```
	sudo nano /etc/systemd/logind.conf
	```

- das eingeben bzw. im file auskommentieren
	```
	HandleLidSwitch=ignore
	HandleLidSwitchExternalPower=ignore
	HandleLidSwitchDocked=ignore
	```

- service neustarten und status überprüfen:

	```
	sudo systemctl restart systemd-logind
	```
	```
	systemctl status systemd-logind
	```

- grub config ändern:
	```
	# grub config öffnen
	sudo nano /etc/default/grub
	```
	```
	# diese linie im file ändern
	GRUB_CMDLINE_LINUX_DEFAULT="quiet consoleblank=60"
	```
	```
	# grub neustarten
	sudo update-grub && sudo reboot
	```

## Extra commands
### basic docker compose stack commands
1. update:
	1. herunterfahren: `docker compose down`
	2. herunterladen: `docker compose pull`
	3. hochfahren: `docker compose up -d`

2. image verwaltung:
	- unnötige alte images löschen: `docker image prune -a`

3. container überprüfung:
	- überprüfen ob die container laufen: `docker ps -a`
	- logs zum container: `docker logs <container-name>`

4. container starten und herunterfahren
	- starten: `docker start <container-name>`
	- herunterfahren: `docker stop <container-name>`
	- neustarten: `docker restart <container-name>`

### ip addresse überprüfen
- `ip addr`
