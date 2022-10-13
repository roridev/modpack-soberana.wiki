## Pre-requisitos

### [`quilt`](https://quiltmc.org/)
O quilt é o programa que carrega os outros mods (modloader).  
Para quem já utilizou mods no passado, ele funciona como o [Forge](https://files.minecraftforge.net) só que é **muito mais leve**.

Para instalar o quilt, baixe ele: <sub> [Universal](https://maven.quiltmc.org/repository/release/org/quiltmc/quilt-installer/latest/quilt-installer-latest.jar) (.jar) </sub>

1. Abra o arquivo, uma tela como esta irá aparecer:

![image](https://user-images.githubusercontent.com/36565196/192268241-fdcb7aaa-b98a-4483-a444-f4ff4eca1d8f.png)

2. Verifique se a versão do Minecraft é igual a: `1.19.2`  

> Nota: Aparentemente a versão `beta.4` está **quebrada**. __Baixe a `beta.3`__

3. Clique em `Install`.


### [`ferium`](https://github.com/gorilla-devs/ferium/)

O ferium é um gerenciador de mods e modpacks que facilita a instalação do modpack.  
Infelismente ele só está disponivel pelo terminal e não possui GUIs oficiais (ainda).

Optei utilizar ele pois a grande maioria dos launchers gráficos requerem uma conta da Microsoft para adicionar contas offline (pirata).
Isso quando essa opção nem se quer existe e você tem que baixar versões "crackeadas" em sites com ~procedência duvidosa~.  

Como a ideia é instalar mods e não cavalos de tróia, optei pelo ferium, por ele mecher diretamente com a pasta mods da `.minecraft` não importa (e ele nem deve checkar) se sua conta é original ou não!  


![image](https://user-images.githubusercontent.com/36565196/192264889-f014629a-0180-493e-91da-2ea0179a096d.png)

> <sub> Exemplo do [PolyMC](https://polymc.org/) taxando quem não pagou pelo jogo.

Para instalar o ferium, baixe ele: <sub> [Windows](https://github.com/gorilla-devs/ferium/releases/download/v4.1.10/ferium-windows-msvc.zip) | [Mac](https://github.com/gorilla-devs/ferium/releases/download/v4.1.10/ferium-macos-x64.zip) (Intel) | [Mac](https://github.com/gorilla-devs/ferium/releases/download/v4.1.10/ferium-macos-arm.zip) (M1) | Linux (Se você precisar de ajuda pra baixar algo da repo, me chame na DM) </sub>

1. Extraia o arquivo zip em uma pasta de sua preferencia (em um lugar de facil acesso)

## Tutorial

Agora que você já tem todos os pre-requisitos, já podemos instalar o modpack.  
A parte mais dificil você já fez, de agora em diante é fácil. 

1. Abra a pasta aonde o ferium foi extraido.    
![image](https://user-images.githubusercontent.com/36565196/192309897-ba606068-746e-4a67-b0bc-ff2baed5238c.png)


Windows:
--- 
2. Aperte Shift+Botão direito do mouse **no espaço em branco da pasta** e clique em "Abrir Janela do PowerShell aqui"  
![image](https://user-images.githubusercontent.com/36565196/192310359-267f8da2-fb55-4d77-85d3-11ef651f777f.png)

3. Digite os seguinte comandos:

> **Nota**
>
> A partir de 11 de outubro de 2022 o servidor conta  
> com duas listas de mods recomendados.  
> [Leia mais sobre aqui](Diferença-entre-os-modpacks)  


```
.\ferium.exe modpack add soberana-basics
```
ou
```
.\ferium.exe modpack add soberana-extras
```

Aperte enter e em seguida:

Ele vai abrir uma janela perguntando onde você quer instalar o modpack.

O padrão dele é o que queremos, simplesmente aperte <kbd>Selecionar Pasta</kbd>.

```
.\ferium.exe modpack upgrade
```
Aperte enter denovo.


Ele vai baixar todos os mods pra você, e *acabou*!

Quando tiver alguma atualização é só rodar o segundo comando que ele vai atualizar tudo pra você.

> Prossiga para [Abrindo os Mods](Abrindo-os-Mods)

Mac/*nix
---

## Flatpack não é suportado. Se vire.  


A **unica coisa** que muda é que nos comandos a barra não é invertida.

```
./ferium modpack add soberana-basics
```
```
./ferium modpack upgrade
```

*Talvez* seja necessário dar permissão para o arquivo executar, você pode fazer isso com:

```
chmod +x ./ferium
```

> Prossiga para [Abrindo os Mods](Abrindo-os-Mods)

