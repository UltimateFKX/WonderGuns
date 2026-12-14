# Pack 1.20.1 Forge

Modpack de **Minecraft 1.20.1 + Forge 47.2.1 ou mais novo** (Java 17).

## Estrutura

```
client+server/   mods que devem ser IGUAIS no servidor e em todos os clients
client/          mods que só o client precisa
server/          mods que só o servidor precisa
client/shaderpacks/   shaderpacks (vão na pasta shaderpacks, não em mods)
```

## Como instalar

**Servidor** — copie para a pasta `mods/`:
- tudo de `client+server/`
- tudo de `server/`

**Client** — copie para a pasta `mods/`:
- tudo de `client+server/`
- tudo de `client/`

E o conteúdo de `client/shaderpacks/` para a pasta `shaderpacks/`.

## Mods

### Armas (client+server)
| Mod | Arquivo |
|---|---|
| Point Blank | `pointblank-forge-1.20.1-1.11.1.jar` |
| Apex Guns | `ApexGunAddon-1.20.1-0.0.2.jar` |
| MrCrayfish's Gun Mod (port 1.20.1) | `CGM-Unofficial-1.4.20+Forge+1.20.1.jar` |
| Framework | `framework-forge-1.20.1-0.8.0.jar` |
| LesRaisins Tactical | `lrtactical-forge-1.20.1-0.4.4.jar` |
| Timeless & Classics Zero | `tacz-forge-1.20.1-1.2.0-hotfix2.jar` |

### Terror (client+server)
| Mod | Arquivo |
|---|---|
| The Broken Script | `thebrokenscript-1.9.3-forge-1.20.1.jar` |
| The Wonderland | `the_wonderland-3.0.3-1.20.1-forge.jar` ([Release](https://github.com/UltimateFKX/WonderGuns/releases/latest)) |
| Dreamshift | `dreamshift-0.2.2-hotfix-forge.jar` ([Release](https://github.com/UltimateFKX/WonderGuns/releases/latest)) |
| Architectury API | `architectury-9.2.14-forge.jar` |

### Veículos (client+server)
| Mod | Arquivo |
|---|---|
| Modern Fighters | `Forge-1.20.1-Modern-Fighters-IA-0.0.9.jar` |
| Immersive Aircraft | `immersive_aircraft-1.5.0+1.20.1-forge.jar` |

### Mecânica e bibliotecas (client+server)
| Mod | Arquivo |
|---|---|
| Immersive Portals | `immersive-portals-3.0.7-all.jar` |
| Cloth Config | `cloth-config-11.1.165-forge.jar` |
| GeckoLib | `geckolib-forge-1.20.1-4.8.6.jar` |

### Otimização (client+server)
| Mod | Arquivo |
|---|---|
| ModernFix | `modernfix-forge-5.28.9-mc1.20.1.jar` |
| FerriteCore | `ferritecore-6.0.1-forge.jar` |
| Krypton Reforged | `KryptonReforged-0.2.3.jar` |
| All The Leaks | `alltheleaks-1.1.6-1.20.1-forge.jar` |
| Distant Horizons | `DistantHorizons-3.4.1-1.20.1-fabric-forge.jar` |

### Só client
| Mod | Arquivo |
|---|---|
| Embeddium | `embeddium-0.3.31+mc1.20.1.jar` |
| Oculus | `oculus-mc1.20.1-1.8.0.jar` |
| BadOptimizations | `BadOptimizations-3.0.1-1.20.1.jar` |
| Sodium Dynamic Lights | `sodium_dynamic_lights-2.0.0-1.20.1-forge.jar` |
| IterationT (shader) | `iterationT 3.2.0.zip` |

### Só servidor
| Mod | Arquivo |
|---|---|
| Chunky (pré-gerador) | `Chunky-1.3.146.jar` |

## Arquivos grandes (fora do git)

Estes dois passam do limite de 100 MB por arquivo do GitHub, então não estão
versionados. Baixe na aba [**Releases**](https://github.com/UltimateFKX/WonderGuns/releases/latest):

- [`dreamshift-0.2.2-hotfix-forge.jar`](https://github.com/UltimateFKX/WonderGuns/releases/latest/download/dreamshift-0.2.2-hotfix-forge.jar) (~322 MB)
- [`the_wonderland-3.0.3-1.20.1-forge.jar`](https://github.com/UltimateFKX/WonderGuns/releases/latest/download/the_wonderland-3.0.3-1.20.1-forge.jar) (~168 MB)

Coloque os dois em `client+server/` depois de baixar. Alternativa oficial:
[Modrinth — Dreamshift](https://modrinth.com/mod/dreamshift) e
[Modrinth — The Wonderland](https://modrinth.com/mod/the-wonderland).

## Observações

- Distant Horizons 3.4.1 exige Oculus 1.8.0+ para funcionar junto com shaders (o pack já usa 1.8.0).
- O CGM oficial parou no 1.19.4; aqui é usado o port não oficial para 1.20.1, exigido pelo Apex Guns.
- Todos os mods são de terceiros — créditos aos autores originais. Não redistribua comercialmente.
