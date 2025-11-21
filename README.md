## Repositorio Trabajo Final SO 🖥️

En este repositorio se encuentran los archivos usados para el trabajo final ✅

En caso de querer probar la ejecución con los archivos revisar el pdf que contiene las diapositivas y los pasos de a continuación. Ambos son clave para ello.

### Pasos ⬇️

Clonar el repositorio:

```bash
git clone https://github.com/Juans3to/ProyectoDataExplorer.git
```

1. Descargar Ansible en la maquina Controller definida en el Vagrantfile o bien en una maquina de su preferencia que cuente con Sistema Operativo linux (Revisar 'Notas' para levantar las VM).

Ejemplo:

```bash
# Entrar a la VM:
vagrant ssh Controller

# Instalar:
sudo apt update
sudo apt install -y software-properties-common python3 sshpass
sudo add-apt-repository --yes --update ppa:ansible/ansible
sudo apt install -y ansible

# Verificar:
ansible --version
```

Levantar las otras 2 VM del Vagrantfile para la instalación de los respectivos programas en cada maquina.

2. Copiar la carpeta 'ansible' dentro de Controller (si uso la maquina del Vagrantfile) y ejecutar estando dentro de ella los siguientes comandos:

```bash
# Comandos:
ansible-playbook playbooks/monitor.yml
ansible-playbook playbooks/web.yml
```
> Con esto cada maquina tendrá los respectivos programas.

Puede visualizar en:

- 192.168.100.4:3000 ⟶ Grafana
- 192.168.100.3:80⟶ Nginx
- 192.168.100.4:9090⟶ Prometheus

Y listo!

### Notas

1. Entrar a la carpeta de ProyectoDataExplorer clonada al inicio de los pasos y ejecutar el siguiente comando:

```bash
# Comando:
vagrant up
```
> Recuerde contar con una app para poder levantar maquinas, en este caso Vagrant y VirtualBox (recomendada).

