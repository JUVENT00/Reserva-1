# Pastagem — multijogador

Terror em 3D no navegador: um pasto na chuva, de noite, e o Tobias. Achem os 5 bilhetes antes da última chuva passar.

**Jogar:** https://juvent00.github.io/Reserva-1/

**Sala só de vocês:** `https://juvent00.github.io/Reserva-1/?sala=qualquernome`

- Quem abre o link entra no mesmo pasto, cada um com corpo (caçador, peão, lavrador ou moça).
- Um dos jogadores roda a cabeça do Tobias e manda pros outros; se ele sair, outro assume na hora.
- Bilhetes e a última chuva valem pro grupo.
- Rede: dois servidores MQTT públicos (EMQX e HiveMQ) por WebSocket — sem servidor próprio.
- Funciona sozinho também: `?solo` no fim do link.

## Créditos
- Personagens e animações de captura de movimento: [Microsoft Rocketbox Avatar Library](https://github.com/microsoft/Microsoft-Rocketbox) (MIT — ver `assets/LICENSE-Rocketbox.md`).
- [three.js](https://threejs.org) (MIT).
