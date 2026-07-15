# Práctica 2do Parcial - Ansible Lab

## Objetivo de la práctica
Crear un laboratorio con dos servidores Linux utilizando Docker y administrarlos con Ansible.

## Comandos para iniciar los contenedores
Para levantar el entorno con los servidores mutables basados en Ubuntu 24.04, ejecuta el siguiente comando en la terminal:

docker compose up -d

## Comando para ejecutar el playbook
Para aprovisionar los servidores y ejecutar de forma automatizada todas las tareas solicitadas, ejecuta:

ansible-playbook -i inventory.ini playbook.yml

## Evidencia de ejecución exitosa
A continuación, se adjunta la captura de pantalla que demuestra el correcto funcionamiento de la práctica:

![Ejecución Exitosa](captura de pantalla.png)