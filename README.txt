OldMinecraft — Minecraft 1.5.2 Preservation Archive

Este repositorio preserva um perfil .minecraft completo do Minecraft 1.5.2,
com instaladores para Windows, macOS e Linux. O objetivo e manter para o futuro
um retrato funcional de uma fase importante da historia do jogo, incluindo os
arquivos do cliente, recursos, bibliotecas, launcher e suporte a mods.

O codigo Java do launcher foi modificado para aceitar varios arquivos .jar no
mesmo perfil. A faixa documentada vai do Alpha v1.0 ate a Beta 1.6.1, que e a
ultima versao confirmada nesta colecao para este launcher. A Beta 1.6.1 esta em
.minecraft/bin/beta-1.6.1.jar. As dependencias ficam protegidas dentro do perfil,
principalmente em .minecraft/lib, e por isso nao aparecem como downloads
separados na interface.

A memoria da JVM pode ser configurada em .minecraft/launch.properties:

  xms=512
  xmx=1024

Os valores sao megabytes: xms e a memoria inicial e xmx e o limite maximo.

O perfil ja contem as bibliotecas Forge/FML para Minecraft 1.5.2 usadas nesta
preservacao. A ultima build publica listada oficialmente para Forge 1.5.2 e
7.8.1.738. Se outra versao do Forge for instalada, troque de forma consistente
as bibliotecas correspondentes em .minecraft/lib e os JARs Forge em .minecraft/bin.
Nao misture bibliotecas de builds diferentes; faca backup antes da troca.

Fontes:
https://minecraft.wiki/w/Versions_missing_from_the_launcher
https://de.minecraft.wiki/w/Beta_1.6.1
https://files.minecraftforge.net/net/minecraftforge/forge/index_1.5.2.html

Os instaladores estao na release:
https://github.com/basiotte/oldminecraft/releases/tag/v1.0.0
