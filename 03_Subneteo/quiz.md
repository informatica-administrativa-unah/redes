# Quiz del tema 03: Subneteo

Antes de leer la [teoría](teoria.md) contestá las tres de "Antes". Al terminar, las cinco de "Después". Respuestas al final.

## Antes de empezar

1. ¿Cuántas direcciones tiene una subred /27, contando red y broadcast?
   - a) 27
   - b) 30
   - c) 32
2. ¿Cuál es la máscara /26 en decimal?
   - a) 255.255.255.128
   - b) 255.255.255.192
   - c) 255.255.255.224
3. Si a una /24 le prestás 2 bits, ¿cuántas subredes salen?
   - a) 2
   - b) 4
   - c) 8

## Al terminar

1. ¿Cuál es la red y el broadcast de 10.0.0.77/26?
   - a) 10.0.0.64 y 10.0.0.127
   - b) 10.0.0.0 y 10.0.0.255
   - c) 10.0.0.76 y 10.0.0.78
2. Una sucursal necesita 50 equipos. ¿Qué prefijo mínimo alcanza?
   - a) /27
   - b) /26
   - c) /25
3. Si se parte 192.168.10.0/24 en subredes /28, ¿de cuánto es el bloque en el último octeto?
   - a) 8
   - b) 16
   - c) 32
4. ¿Es válida 172.20.38.255/23 como dirección de un equipo?
   - a) No, termina en 255
   - b) Sí, la red es 172.20.38.0 y el broadcast es 172.20.39.255
   - c) Solo si es el gateway
5. ¿Cuál es la wildcard de una máscara /27?
   - a) 0.0.0.31
   - b) 0.0.0.27
   - c) 255.255.255.224

## Respuestas

Antes: 1 c, 2 b, 3 b.
Después: 1 a, 2 b (un /26 da 62 hosts útiles; un /27 solo 30), 3 b, 4 b, 5 a.

Si fallaste dos o más, repasá "El método en seis pasos" y los casos resueltos 1 y 2. Después corré `python herramientas/revisar.py` con los ejercicios de nivel 1 y 2.

Quiz armado por la comunidad con ayuda de IA. Si algo está mal, abrí un issue de "error en material".
