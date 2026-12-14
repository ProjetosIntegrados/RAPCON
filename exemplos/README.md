# Exemplos de uso do RAPCON

## Situação do exemplo

Em um levantamento topográfico, alguns pontos complementares são medidos com trena e nível a partir de um ponto já levantado, como o terreno natural (TN) e a cerca ao lado de uma faixa. São registradas a **distância horizontal** e a **diferença de cota** em relação ao ponto anterior.

O RAPCON cria os pontos COGO na direção indicada pelo usuário. Caso os pontos integrem a definição da superfície, sua reconstrução permite atualizar o modelo do terreno.

O arquivo `exemplo_01.dwg` contém quatro pontos de partida. A descrição de cada um apresenta as medidas de campo utilizadas neste exemplo.

## Requisitos

- Autodesk Civil 3D (versão testada informada pela equipe: **2027**).
- [`RAPCON.lsp`](../src/RAPCON/RAPCON.lsp).
- [`exemplo_01.dwg`](exemplo_01.dwg).
- UCS em **World**, vista em planta, OSNAP *Node* ativo e `OSNAPZ=0`.
- Em *Point Creation*, configurar **Prompt For Descriptions** e **Prompt For Elevations** para solicitar descrição e cota manualmente.

## Passo a passo

### 1. Abrir o desenho e carregar a rotina

1. Abra `exemplo_01.dwg`.
2. Digite `APPLOAD`, selecione `src/RAPCON/RAPCON.lsp` e clique em **Load**.
3. A mensagem “R.A.P.C.O.N - Random Points Created Out of Nothing” confirma o carregamento.

### 2. Configurar a seleção do ponto inicial

Ative *Node* nas opções de Object Snap (F3 liga ou desliga o OSNAP). Defina `OSNAPZ=0` para preservar a elevação do ponto capturado. Confira a cota do ponto inicial antes de executar o comando.

### 3. Executar o comando

Digite `RAPCON` e responda às perguntas:

| Pergunta | O que fazer |
|---|---|
| Selecione ponto de partida | Clique no centro do ponto COGO **56677** (descrição `10-4TN 8+1CE`) |
| Determine a direção | Clique em um ponto perpendicular à faixa, seguindo o alinhamento dos pontos vizinhos |
| Distância do ponto anterior | `10` |
| Diferença de cota (+/-) | `-4` |
| Descrição do novo ponto | `TN` |

O ponto **TN** é criado. Em seguida, informe os dados do segundo ponto:

| Pergunta | Valor |
|---|---|
| Distância do ponto anterior | `8` (a partir do TN, o último ponto criado) |
| Diferença de cota (+/-) | `1` (em relação ao TN) |
| Descrição do novo ponto | `CERCA` |

Pressione Enter sem digitar uma nova distância para encerrar.

A descrição `10-4TN 8+1CE` indica 10 m e −4 m até o TN, seguidos de 8 m e +1 m até a cerca.

### 4. Conferir o resultado

A linha de comando apresenta X, Y e Z de cada ponto criado. Confira os valores com as equações do [memorial de cálculo](../docs/memorial_calculo_rapcon.md).

| Ponto | X (m) | Y (m) | Z (m) |
|---|---:|---:|---:|
| Ponto de partida (56677) | 411884,1074 | 6807322,2881 | 473,337 |
| TN | 411892,8662 | 6807327,1134 | 469,337 |
| CERCA | 411899,8732 | 6807330,9737 | 470,337 |

A distância horizontal entre o ponto inicial e o TN é aproximadamente 10,000 m e, entre o TN e a cerca, 8,000 m. As cotas são 473,337 − 4 = 469,337 m e 469,337 + 1 = 470,337 m. As coordenadas da tabela são as registradas na demonstração e estão arredondadas; a reprodução dos valores horizontais depende da mesma direção selecionada no desenho.

![Coordenadas na linha de comando](image.png)

### 5. Atualizar a superfície

No *Toolspace → Prospector*, verifique se os novos pontos estão incluídos no grupo de pontos utilizado pela superfície **PROJ**. Atualize o grupo, se necessário, e clique com o botão direito na superfície para escolher **Rebuild**.

**Antes:**

![Superfície antes do Rebuild](<Captura de tela 2026-11-25 201726.png>)

**Depois:**

![Superfície depois do Rebuild](image-1.png)

### 6. Repetir para os outros pontos

Repita os passos 3 a 5 para os outros pontos de partida destacados no desenho:

| Ponto de partida | Descrição | Distância TN (m) | ΔZ TN (m) | Distância CERCA (m) | ΔZ CERCA (m) |
|---|---|---:|---:|---:|---:|
| 56677 | `10-4TN 8+1CE` | 10 | −4 | 8 | +1 |
| 55543 | `15-5TN 4+2CE` | 15 | −5 | 4 | +2 |
| 56676 | `15-3TN 5+1CE` | 15 | −3 | 5 | +1 |
| 55555 | `15-3TN 5+3CE` | 15 | −3 | 5 | +3 |

## Observações

- Cada distância e diferença de cota é medida em relação ao ponto criado imediatamente antes.
- A direção permanece fixa durante toda a sequência. Para uma nova direção, encerre e execute o comando novamente.
- Se o comando não solicitar descrição ou cota, revise as configurações de *Point Creation*.
