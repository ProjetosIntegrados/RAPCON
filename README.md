# RAPCON

**RAPCON** (*Random Points Created Out of Nothing*) é uma rotina em AutoLISP para o **Autodesk Civil 3D** que automatiza a criação de pontos COGO a partir de um ponto existente, uma direção, distâncias horizontais e diferenças de cota.

Projeto desenvolvido na disciplina ENG01066 — Projetos Integrados III, Engenharia Civil, UFRGS (2026/2).

> [!WARNING]
> Este projeto possui finalidade educacional. Os resultados devem ser verificados independentemente antes de qualquer aplicação profissional.

## Descrição

Em levantamentos topográficos, pontos como o terreno natural (TN) e cercas podem ser levantados com trena e nível a partir de pontos de coordenadas conhecidas. As distâncias horizontais e diferenças de cota registradas em campo permitem calcular as coordenadas dos pontos complementares.

O RAPCON elimina a necessidade de calcular e inserir manualmente cada coordenada. O usuário seleciona um ponto de partida, define a direção e informa a distância, a diferença de cota e a descrição de cada novo ponto. A rotina calcula X, Y e Z e cria os pontos COGO em sequência, sempre tomando o último ponto como referência e mantendo a direção inicial.

![Esquema geométrico do cálculo em planta e perfil](docs/figuras/esquema_geometrico.svg)

A dedução das equações e a convenção angular são apresentadas no [memorial de cálculo](docs/memorial_calculo_rapcon.md).

## Requisitos e compatibilidade

| Ambiente | Situação |
|---|---|
| Autodesk Civil 3D 2027 (inclui AutoCAD 2027) | Versão de teste informada pela equipe do projeto. |
| Outras versões do Civil 3D | Compatibilidade não verificada. |
| AutoCAD convencional, sem Civil 3D | A função de cálculo pode ser testada em ambiente com AutoLISP compatível; a criação de pontos COGO não é suportada pela rotina nesse ambiente, pois depende do comando `-CREATEPOINTMANUAL` do Civil 3D. Não há registro de teste independente no AutoCAD convencional. |

A rotina não exige Python nem bibliotecas externas. Para utilização, recomenda-se:

- Trabalhar em coordenadas cartesianas do desenho, com UCS em **World** (WCS), vista em planta e unidades coerentes com as medições de campo.
- Em *Point Creation*, configurar **Prompt For Descriptions** e **Prompt For Elevations** para solicitar manualmente a descrição e a cota de cada ponto. A sequência esperada é posição, descrição e cota.
- Ativar o OSNAP **Node** para selecionar o ponto inicial e definir `OSNAPZ` como `0` para preservar a elevação do ponto capturado.

## Instalação

1. Acesse [Releases](../../releases/latest) e baixe o arquivo `RAPCON.lsp`, se disponibilizado como anexo. Alternativamente, baixe o código-fonte da versão ou [o arquivo LSP do repositório](src/RAPCON/RAPCON.lsp) e salve-o localmente.
2. No Civil 3D, digite `APPLOAD`.
3. Selecione `RAPCON.lsp` e clique em **Load**. Se utilizar o ZIP completo, o arquivo está em `src/RAPCON/`.
4. Aguarde a mensagem de carregamento na linha de comando.

Para carregar a rotina automaticamente, adicione o arquivo à *Startup Suite* da janela `APPLOAD`, observando as configurações de segurança e pastas confiáveis do AutoCAD.

## Uso

1. Confira o sistema de coordenadas e as configurações de criação de pontos descritas acima.
2. Digite `RAPCON` na linha de comando.
3. Selecione o ponto COGO de partida com OSNAP *Node* e confirme sua cota.
4. Clique em um segundo ponto para definir a direção. Sua projeção horizontal deve ser diferente da do ponto de partida.
5. Para cada novo ponto, informe:
   - a **distância horizontal** a partir do ponto anterior;
   - a **diferença de cota** em relação ao ponto anterior (positiva para subida, negativa para descida; Enter adota zero);
   - a **descrição**, por exemplo, `TN` ou `CERCA`.
6. Pressione Enter sem informar a próxima distância para encerrar.

Exemplo de sessão:

```text
Comando: RAPCON
Selecione ponto de partida: (clique no ponto COGO)
Determine a direção: (clique na direção desejada)
Distância do ponto anterior <Enter para encerrar>: 10
Diferença de cota do ponto anterior (+/-) <0>: -4
Descrição do novo ponto: TN
Coordenadas do novo ponto:
X: ...
Y: ...
Z: ...
Distância do ponto anterior <Enter para encerrar>: 8
Diferença de cota do ponto anterior (+/-) <0>: 1
Descrição do novo ponto: CERCA
Coordenadas do novo ponto:
X: ...
Y: ...
Z: ...
Distância do ponto anterior <Enter para encerrar>:
RAPCON: 2 ponto(s) criado(s).
```

A segunda distância e a segunda diferença de cota são relativas ao TN, e não ao ponto inicial. Caso os novos pontos devam compor uma superfície, verifique se integram um grupo de pontos utilizado na definição dessa superfície e execute *Rebuild* quando necessário.

### Vídeo de demonstração

https://github.com/user-attachments/assets/225b574d-b4ba-424a-a27d-63f8d61b504a

## Exemplos

O diretório [`exemplos/`](exemplos/) contém um passo a passo, o desenho de levantamento `exemplo_01.dwg`, as coordenadas de conferência e imagens da aplicação da rotina na criação de pontos de TN e cerca e na atualização da superfície.

## Testes

O diretório [`tests/`](tests/) contém seis casos de teste da função `rapcon-calcular-coordenadas`: direções de 0°, 45°, 90° e 180°, diferenças de cota, distância zero e deslocamento além do ponto que define a direção.

Para executar os testes em um ambiente AutoLISP compatível, preferencialmente no Civil 3D 2027:

1. `APPLOAD` → `src/RAPCON/RAPCON.lsp`.
2. `APPLOAD` → `tests/teste_calculo_coordenadas.lsp`.
3. Digite `RAPCON_TESTES`.

Cada caso exibe `[PASSOU]` ou `[FALHOU]`, seguido do total. A tolerância de comparação é de $10^{-6}$ unidades do desenho para cada coordenada. Esses testes verificam o cálculo geométrico isolado; a criação efetiva de pontos COGO é demonstrada no exemplo e deve ser conferida no Civil 3D.

## Limitações

- A direção permanece fixa durante cada execução; para mudar de direção, inicie uma nova execução do comando.
- A distância informada deve ser horizontal, não inclinada. A rotina não realiza redução de distâncias inclinadas, transformação de sistemas de coordenadas nem correção de projeções cartográficas.
- As coordenadas dependem da precisão do ponto inicial, da direção selecionada e das medições informadas. Verifique os dados de campo e os resultados.
- A configuração dos comandos de criação de pontos pode variar entre versões e desenhos. A compatibilidade com versões diferentes da informada não foi verificada.

## Estrutura do projeto

```text
RAPCON/
├── src/RAPCON/
│   └── RAPCON.lsp
├── tests/
│   └── teste_calculo_coordenadas.lsp
├── exemplos/
│   ├── README.md
│   ├── exemplo_01.dwg
│   └── imagens de demonstração (.png)
├── docs/
│   ├── memorial_calculo_rapcon.md
│   └── figuras/
│       └── esquema_geometrico.svg
├── .gitignore
├── LICENSE
└── README.md
```

## Desenvolvimento

A função `rapcon-calcular-coordenadas` concentra o cálculo geométrico, sem interação com o desenho ou com o usuário. O comando `RAPCON` gerencia as entradas, mantém a direção de referência e chama a função `rapcon-criar-ponto` para inserir o ponto COGO.

Para contribuir, abra uma *issue*, desenvolva a alteração em uma *branch* e envie um *Pull Request*.

## Autores

**Alunos**

- Milena Dressler (2026/2)
- Vitor Salbego (2026/2)

**Professores orientadores**

- Felipe Pinto da Motta Quevedo
- Felipe Schaedler de Almeida

## Referências

- Autodesk. [angle (AutoLISP)](https://help.autodesk.com/view/ACDLT/2026/ENU/?guid=GUID-F28755D4-E89F-43EF-8E76-40518C7E2728).
- Autodesk. [polar (AutoLISP)](https://help.autodesk.com/cloudhelp/2021/ENU/AutoCAD-AutoLISP-Reference/files/GUID-6A84BFD3-8788-45B1-AB52-5E83F0C5286E.htm).
- Autodesk. [Civil 3D — Edit Feature Settings: Point](https://help.autodesk.com/cloudhelp/2025/ENU/Civil3D-UserGuide/files/GUID-CC37A096-19E6-4F8B-AB92-278FB5B69ECD.htm).

## Licença

Distribuído sob a licença MIT. Consulte [`LICENSE`](LICENSE).
