# Memorial de cálculo — RAPCON

ENG01066 — Projetos Integrados III | Engenharia Civil — UFRGS | 2026/2

## 1. Objetivo

Determinar as coordenadas tridimensionais de pontos complementares a um levantamento topográfico a partir de um ponto de coordenadas conhecidas, de uma direção de referência e das distâncias horizontais e diferenças de cota medidas em campo. O cálculo é realizado no plano horizontal para as coordenadas X e Y e por incrementos de elevação para a coordenada Z.

A rotina admite uma sequência de pontos, como terreno natural (TN) e cerca, mantendo a direção escolhida no início do comando.

## 2. Dados de entrada e notação

| Símbolo | Definição | Unidade |
|---|---|---|
| $P_0=(X_0,Y_0,Z_0)$ | Ponto inicial, de coordenadas conhecidas | m |
| $D=(X_D,Y_D,Z_D)$ | Ponto que define a direção de referência | m |
| $P_i=(X_i,Y_i,Z_i)$ | Novo ponto de índice $i$ | m |
| $d_i$ | Distância horizontal do ponto $P_{i-1}$ até $P_i$ | m |
| $\Delta Z_i$ | Diferença de cota entre $P_{i-1}$ e $P_i$ | m |
| $\theta$ | Ângulo de direção medido a partir de +X | rad |
| $s_i$ | Distância horizontal acumulada desde $P_0$ | m |

As unidades indicadas correspondem a um desenho em metros. Se forem utilizadas outras unidades lineares, as coordenadas, distâncias e diferenças de cota devem estar expressas na mesma unidade. A descrição de cada ponto é uma entrada adicional para a criação dos pontos COGO, sem influência no cálculo geométrico.

## 3. Representação gráfica

![Esquema geométrico em planta e perfil longitudinal](figuras/esquema_geometrico.svg)

**Figura 1 —** Esquema gráfico técnico da geometria utilizada pelo RAPCON. Em planta, a direção é definida pelo ponto inicial $P_0$ e pelo ponto auxiliar $D$. No perfil, as diferenças de cota são medidas entre pontos consecutivos. Representação esquemática, sem escala.

## 4. Determinação da direção e convenção angular

Adota-se o sistema cartesiano do desenho com UCS coincidente com WCS (*World Coordinate System*) e plano XY horizontal. A direção é determinada pelas projeções horizontais do ponto inicial e do ponto auxiliar:

$$
\Delta X_D=X_D-X_0,\qquad \Delta Y_D=Y_D-Y_0
$$

O comprimento horizontal do vetor de referência é:

$$
L_D=\sqrt{(\Delta X_D)^2+(\Delta Y_D)^2}
$$

Para definir uma direção válida, deve-se ter $L_D>0$. A cota do ponto auxiliar não participa da determinação da direção horizontal.

O ângulo pode ser expresso matematicamente pela função de dois argumentos:

$$
\theta=\operatorname{atan2}(\Delta Y_D,\Delta X_D)\pmod{2\pi}
$$

O valor é representado no intervalo $0\leq\theta<2\pi$. No código, utiliza-se a função AutoLISP `angle`, que retorna o ângulo em radianos, medido a partir do eixo X positivo do plano de construção, no sentido anti-horário. O uso do WCS evita incompatibilidades entre essa referência e a função `polar`, utilizada na rotina para manter a direção inicial.

| Ângulo (graus) | Ângulo (rad) | Direção |
|---:|---:|---|
| 0° | 0 | +X |
| 90° | $\pi/2$ | +Y |
| 180° | $\pi$ | −X |
| 270° | $3\pi/2$ | −Y |

A convenção matemática não deve ser confundida com o azimute topográfico contado no sentido horário a partir do Norte. Quando +Y corresponde ao Norte e +X ao Leste, o azimute $A$ pode ser relacionado ao ângulo matemático por $\theta=(\pi/2-A)\pmod{2\pi}$, com ambos expressos em radianos. A rotina não solicita o azimute: o usuário indica graficamente a direção.

## 5. Dedução das coordenadas horizontais

O vetor unitário associado à direção escolhida é:

$$
\mathbf{u}=\frac{(\Delta X_D,\Delta Y_D)}{L_D}=(\cos\theta,\sin\theta)
$$

Para uma distância horizontal $d_i$, o deslocamento no plano XY é o produto da distância pelo vetor unitário:

$$
(\Delta X_i,\Delta Y_i)=d_i\mathbf{u}
$$

Por projeção nos eixos cartesianos, obtêm-se:

$$
\Delta X_i=d_i\cos\theta
$$

$$
\Delta Y_i=d_i\sin\theta
$$

Somando os incrementos às coordenadas do ponto anterior, resultam as equações implementadas no RAPCON:

$$
\boxed{X_i=X_{i-1}+d_i\cos\theta}
$$

$$
\boxed{Y_i=Y_{i-1}+d_i\sin\theta}
$$

Para $d_i\geq 0$, a conferência da distância horizontal resulta em:

$$
\sqrt{(X_i-X_{i-1})^2+(Y_i-Y_{i-1})^2}
=d_i\sqrt{\cos^2\theta+\sin^2\theta}=d_i
$$

A distância deve ser informada horizontalmente. Caso a medição de campo seja inclinada, sua redução ao plano horizontal deve ser realizada antes da entrada no programa.

## 6. Tratamento das diferenças de cota

A diferença de cota é definida pela elevação do novo ponto menos a elevação do ponto anterior:

$$
\Delta Z_i=Z_i-Z_{i-1}
$$

Isolando a elevação procurada:

$$
\boxed{Z_i=Z_{i-1}+\Delta Z_i}
$$

- $\Delta Z_i>0$: o novo ponto está acima do ponto anterior.
- $\Delta Z_i<0$: o novo ponto está abaixo do ponto anterior.
- $\Delta Z_i=0$: o novo ponto possui a mesma cota do ponto anterior. No comando, Enter sem valor para a diferença de cota adota zero.

A diferença de cota não altera as coordenadas X e Y. Cada incremento deve ser referido ao ponto criado imediatamente antes, e não necessariamente ao ponto inicial do levantamento.

## 7. Cálculo de pontos sucessivos

Para o primeiro ponto, a referência é $P_0$. Após a criação, $P_1$ passa a ser a referência de $P_2$, e assim sucessivamente. Como a direção permanece constante durante a execução, define-se:

$$
s_n=\sum_{i=1}^{n}d_i
$$

Somando as equações de cada etapa, obtêm-se as coordenadas acumuladas:

$$
\boxed{X_n=X_0+\cos\theta\sum_{i=1}^{n}d_i}
$$

$$
\boxed{Y_n=Y_0+\sin\theta\sum_{i=1}^{n}d_i}
$$

$$
\boxed{Z_n=Z_0+\sum_{i=1}^{n}\Delta Z_i}
$$

Essas expressões são equivalentes ao cálculo incremental implementado, desde que a direção permaneça fixa. Um novo comando deve ser iniciado quando for necessário adotar outra direção.

## 8. Exemplos de cálculo

### 8.1. Exemplo de referência — direção de 0°

Dados: $P_0=(1000,2000,50)$ m, $\theta=0$, $d_1=20$ m e $\Delta Z_1=1{,}5$ m.

$$
X_1=1000+20\cos(0)=1020\ \mathrm{m}
$$

$$
Y_1=2000+20\sin(0)=2000\ \mathrm{m}
$$

$$
Z_1=50+1{,}5=51{,}5\ \mathrm{m}
$$

Portanto, $P_1=(1020;2000;51{,}5)$ m. Esse é o primeiro caso do arquivo de testes.

### 8.2. Exemplo de pontos sucessivos — TN e cerca

Para demonstrar o cálculo incremental em uma direção oblíqua, adota-se um ponto inicial ilustrativo $P_0=(1000;2000;50)$ m e um ponto auxiliar $D=(1010;2010;50)$ m. São utilizadas as medições de campo do ponto 56677 do exemplo disponível no repositório: 10 m e −4 m até o TN, seguidos de 8 m e +1 m até a cerca. As coordenadas iniciais e a direção desta demonstração são simplificadas para permitir a conferência manual; não correspondem às coordenadas do DWG.

$$
\theta=\operatorname{atan2}(10,10)=\frac{\pi}{4}=45^\circ
$$

**Ponto 1 — TN**

$$
X_1=1000+10\cos(45^\circ)=1007{,}0711\ \mathrm{m}
$$

$$
Y_1=2000+10\sin(45^\circ)=2007{,}0711\ \mathrm{m}
$$

$$
Z_1=50-4=46{,}0000\ \mathrm{m}
$$

**Ponto 2 — cerca**

$$
X_2=1000+(10+8)\cos(45^\circ)=1012{,}7279\ \mathrm{m}
$$

$$
Y_2=2000+(10+8)\sin(45^\circ)=2012{,}7279\ \mathrm{m}
$$

$$
Z_2=46+1=47{,}0000\ \mathrm{m}
$$

| Ponto | Distância incremental (m) | Diferença de cota (m) | X (m) | Y (m) | Z (m) |
|---|---:|---:|---:|---:|---:|
| Inicial | — | — | 1000,0000 | 2000,0000 | 50,0000 |
| TN | 10 | −4 | 1007,0711 | 2007,0711 | 46,0000 |
| Cerca | 8 | +1 | 1012,7279 | 2012,7279 | 47,0000 |

A distância horizontal acumulada é de 18 m e a diferença de cota total é de −3 m. Os cálculos utilizam a precisão integral dos valores intermediários; somente a apresentação foi arredondada para quatro casas decimais.

O [exemplo com o desenho de levantamento](../exemplos/README.md) apresenta a aplicação prática com as coordenadas do Civil 3D.

## 9. Implementação e verificação

O arquivo [`RAPCON.lsp`](../src/RAPCON/RAPCON.lsp) separa o cálculo geométrico da interação com o usuário e da criação de pontos:

| Elemento | Função |
|---|---|
| `rapcon-calcular-coordenadas` | Calcula as três coordenadas e retorna uma lista (X Y Z). |
| `c:RAPCON` | Lê os dados, determina a direção uma vez, mantém a referência angular e atualiza o ponto de partida a cada iteração. |
| `rapcon-criar-ponto` | Envia posição, descrição e elevação ao comando `-CREATEPOINTMANUAL` do Civil 3D. |

A função `angle` determina o ângulo de referência. No comando principal, `polar` gera um ponto auxiliar unitário na direção original a partir do ponto atual. A função de cálculo utiliza `cos` e `sin` nas coordenadas horizontais e soma a diferença de cota à coordenada Z.

O arquivo [`teste_calculo_coordenadas.lsp`](../tests/teste_calculo_coordenadas.lsp) contém seis casos de teste. A comparação é efetuada coordenada a coordenada, com tolerância de $10^{-6}$ unidades do desenho.

| Caso | Resultado esperado (X; Y; Z) |
|---|---|
| Exemplo de referência, 0° | (1020; 2000; 51,5) |
| Direção de 90° | (1000; 2020; 51,5) |
| Direção de 180° e cota negativa | (492; 500; 9,5) |
| Direção de 45° | (10; 10; −4) |
| Distância zero | (100; 200; 32) |
| Deslocamento além do ponto de direção | (18; 0; 0) |

Os testes acima verificam a função matemática, não a integração com os comandos do Civil 3D. A criação dos pontos COGO e a atualização da superfície são ilustradas no exemplo prático do projeto.

## 10. Hipóteses e limitações

- Consideram-se coordenadas cartesianas no WCS, plano XY horizontal e distâncias nas mesmas unidades do desenho.
- O ponto auxiliar deve possuir coordenadas horizontais distintas das do ponto inicial; a rotina não possui verificação específica dessa condição.
- As distâncias de campo devem ser horizontais e não negativas. O código não impede a digitação de uma distância negativa, que matematicamente inverte o sentido do deslocamento naquela etapa.
- O OSNAP *Node* deve ser empregado para capturar a posição do ponto inicial, com `OSNAPZ=0` para preservar seu Z. A rotina não converte sistemas de coordenadas nem corrige dados de campo.
- O funcionamento completo foi documentado para Civil 3D 2027. Não há registro de teste independente no AutoCAD convencional nem em outras versões. A criação de pontos COGO depende de `-CREATEPOINTMANUAL` e da configuração dos prompts de descrição e cota. A rotina de cálculo isolada não depende desse comando.

## Referências

- Autodesk. [angle (AutoLISP)](https://help.autodesk.com/view/ACDLT/2026/ENU/?guid=GUID-F28755D4-E89F-43EF-8E76-40518C7E2728).
- Autodesk. [polar (AutoLISP)](https://help.autodesk.com/cloudhelp/2021/ENU/AutoCAD-AutoLISP-Reference/files/GUID-6A84BFD3-8788-45B1-AB52-5E83F0C5286E.htm).
- Autodesk. [Civil 3D — Edit Feature Settings: Point](https://help.autodesk.com/cloudhelp/2025/ENU/Civil3D-UserGuide/files/GUID-CC37A096-19E6-4F8B-AB92-278FB5B69ECD.htm).
