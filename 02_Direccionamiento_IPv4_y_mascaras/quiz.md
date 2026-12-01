# Quiz del tema 02: Direccionamiento IPv4 y máscaras

Contestá las tres de "Antes" sin mirar la [teoría](teoria.md). Al terminar el tema, las cinco de "Después". Respuestas al final.

## Antes de empezar

1. ¿Cuántos valores distintos caben en 8 bits?
   - a) 8
   - b) 255
   - c) 256
2. ¿A qué número decimal equivale `11000000`?
   - a) 128
   - b) 192
   - c) 224
3. ¿Cuántos bits tiene una dirección IPv4?
   - a) 16
   - b) 32
   - c) 64

## Al terminar

1. ¿Cuál es la red de 192.168.1.130/25?
   - a) 192.168.1.0
   - b) 192.168.1.128
   - c) 192.168.1.130
2. ¿Cuál de estas es privada?
   - a) 172.32.0.1
   - b) 172.20.0.1
   - c) 200.20.0.1
3. ¿Qué prefijo tiene la máscara 255.255.255.224?
   - a) /26
   - b) /27
   - c) /28
4. 192.168.10.20 y 192.168.10.200 con máscara 255.255.255.128, ¿están en la misma red?
   - a) Sí, los dos empiezan con 192.168.10
   - b) No, uno cae en la red .0 y el otro en la .128
   - c) Depende del gateway
5. ¿Qué dirección se usa para mandar a todos los equipos de la red?
   - a) La de red
   - b) El gateway
   - c) El broadcast

## Respuestas

Antes: 1 c, 2 b, 3 b.
Después: 1 b, 2 b (el rango privado va de 172.16 a 172.31), 3 b, 4 b, 5 c.

Si fallaste dos o más, volvé a "La máscara de subred" y "Cómo sacar la red: la operación AND", y repetí los ejercicios de nivel 1 de `ejercicios/subneteo.yml`.

Quiz armado por la comunidad con ayuda de IA. Si algo está mal, abrí un issue de "error en material".
