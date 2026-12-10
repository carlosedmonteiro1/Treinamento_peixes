# Identificador de Peixes por Foto

**Trabalho Final — Disciplina de Inteligência Artificial**  
*Soluções de IA para problemas do mundo real: Aprendizagem Baseada em Projetos*

## Integrantes da Equipe
- Carlos Eduardo Monteiro de Medeiros
- Keven Willians
- Henrique Camilo Felippe

---

## Proposta e Objetivos
A identificação visual de espécies marinhas costuma depender de conhecimento técnico ou guias manuais. Este projeto propõe uma prova de conceito (MVP) de classificação automática de espécies de peixes a partir de fotografias, validando todo o ciclo de aprendizado de máquina:

1. **Coleta, curadoria e limpeza de dados** a partir de uma base pública;
2. **Extração de atributos visuais** combinando **cor e silhueta (forma)** de maneira leve e reprodutível;
3. **Treinamento, validação cruzada e ajustes (Etapa 4)** com métricas formais de classificação;
4. **Entrega de protótipo funcional** executável tanto no Google Colab quanto diretamente no navegador, sem necessidade de servidor.

### Espécies Reconhecidas
- *Lutjanus bohar* (22 imagens)
- *Lutjanus sebae* (18 imagens)
- *Oxymonacanthus longirostris* (26 imagens)

---

## Base de Dados
- **Fonte:** subconjunto curado do [Fish Species Image Data — Kaggle](https://www.kaggle.com/datasets/sripaadsrinivasan/fish-species-image-data) (Sripaad Srinivasan).
- **Pré-processamento:** seleção das fotografias das três espécies estudadas, normalização de orientação EXIF e eliminação de duplicatas exatas por hash SHA-256.
- **Divisão estratificada (`random_state=42`):** 66 imagens válidas no total, sendo **49 para treino (75%)** e **17 para teste reservado (25%)**.

---

## Tecnologias e Bibliotecas
- **Ambiente de desenvolvimento:** Google Colab e navegador web
- **Linguagens:** Python 3, HTML5, CSS3 e JavaScript (Vanilla)
- **Bibliotecas Python:** `numpy`, `Pillow` (PIL), `scikit-learn`, `pandas`

---

## Como o Modelo Funciona
Para cada imagem, é feita uma amostragem uniforme em grade `72 × 72` e são extraídos **320 atributos**:

1. **Atributos de Cor (192 valores):** histogramas de 8 faixas em 8 canais (`R`, `G`, `B`, `R-G`, `G-B`, `R-B`, saturação e luminosidade média) sobre três regiões (imagem inteira, região intermediária e região central), com normalização por raiz quadrada.
2. **Atributos de Silhueta / Formato (128 valores):** descritor **HOG simplificado** (*Histogram of Oriented Gradients*) calculado sobre a imagem em escala de cinza, dividindo a grade em `4 × 4` células com 8 orientações de gradiente e normalização L2.

Os 320 atributos alimentam uma **Regressão Logística multinomial** (`C=3`). Na inferência, aplica-se a função **Softmax** para exibir a probabilidade estimada de cada espécie, além de um alerta automático quando a confiança fica abaixo de 60% ou quando a imagem possui poucos contornos detectados.

---

## Etapa 4 — Testes, Melhorias e Resultados

### Evolução: Só Cor vs. Cor + Silhueta (Validação Cruzada no Treino)
Na versão inicial (baseada apenas em histogramas de cor), o modelo sofria com variações de iluminação subaquática e confundia espécies com paleta parecida. A inclusão de atributos de **silhueta (HOG)** gerou um ganho de mais de **20 pontos percentuais** na validação cruzada:

| Modelo / Conjunto de Atributos | Acurácia CV (média) | Desvio padrão |
| :--- | :---: | :---: |
| Só Cor (192) · LogisticRegression (`C=3.0`) | 75,3% | ± 12,4% |
| Cor + Silhueta (320) · LogisticRegression (`C=0.5`) | **95,8%** | ± 5,2% |
| Cor + Silhueta (320) · LogisticRegression (`C=1.0`) | 93,8% | ± 5,1% |
| Cor + Silhueta (320) · LogisticRegression (`C=3.0`) | 93,8% | ± 5,1% |
| Cor + Silhueta (320) · LogisticRegression (`C=10.0`) | 93,8% | ± 5,1% |
| Cor + Silhueta (320) · SVM (`RBF, C=3.0`) | **95,8%** | ± 5,2% |
| Cor + Silhueta (320) · RandomForest (`200 árvores`) | **95,8%** | ± 5,2% |

### Avaliação Final no Conjunto de Teste Reservado (17 imagens)
- **Acurácia geral:** **94,1%** (16 acertos em 17 imagens)
- **F1-score Macro:** **93,3%** | **F1-score Ponderado:** **94,2%**

| Espécie | Precisão | Recall | F1-score | Suporte |
| :--- | :---: | :---: | :---: | :---: |
| *Lutjanus bohar* | 100,0% | 83,3% | 90,9% | 6 |
| *Lutjanus sebae* | 80,0% | 100,0% | 88,9% | 4 |
| *Oxymonacanthus longirostris* | 100,0% | 100,0% | 100,0% | 7 |

### Matriz de Confusão (linhas = real, colunas = previsto)

| Real \ Previsto | *Lutjanus bohar* | *Lutjanus sebae* | *Oxymonacanthus longirostris* |
| :--- | :---: | :---: | :---: |
| ***Lutjanus bohar*** | 5 | 1 | 0 |
| ***Lutjanus sebae*** | 0 | 4 | 0 |
| ***Oxymonacanthus longirostris*** | 0 | 0 | 7 |

---

## Estrutura do Repositório
- `Identificador_de_peixes.html` — Protótipo web standalone (roda 100% offline no navegador com os pesos de Cor + Silhueta já embarcados).
- `Treinamento_peixes.ipynb` — Notebook do Google Colab com inferência, cálculo de métricas salvas, validação cruzada e reprodução completa do treinamento.
- `modelo_treinado.json` — Pesos, vieses e métricas exportados do treinamento mais recente.
- `README.md` — Documentação do projeto.

---

## Como Executar

### 1. Protótipo Web (mais rápido)
1. Baixe ou clone este repositório.
2. Abra o arquivo `Identificador_de_peixes.html` diretamente em qualquer navegador moderno (Chrome, Firefox, Edge).
3. Clique em **Escolher foto** e selecione uma imagem (`.jpg`, `.png` ou `.webp`) com um único peixe em destaque.

### 2. Notebook no Google Colab
1. Abra o arquivo `Treinamento_peixes.ipynb` no [Google Colab](https://colab.research.google.com/).
2. Execute as duas primeiras células de código para testar a classificação com os pesos pré-treinados.
3. Execute a célula da **Etapa 4** para visualizar as métricas detalhadas e a matriz de confusão.
4. *(Opcional)* Para reproduzir o treinamento e a validação cruzada, envie um `.zip` com as subpastas das espécies (ou o ZIP original do Kaggle) em `/content` e execute as duas últimas células.

---

## Limitações e Trabalhos Futuros
- O modelo é restrito às três espécies treinadas (outras espécies ou imagens sem peixe também receberão uma das três classes; há avisos automáticos para confiança abaixo de 60% ou imagens sem contornos definidos).
- Por se tratar de um conjunto enxuto (66 imagens), fotos com ângulos extremos ou iluminação muito distinta podem gerar confusões pontuais (como 1 foto de *Lutjanus bohar* classificada como *Lutjanus sebae*).
- **Próximos passos:** ampliar o conjunto de dados e o número de espécies, aplicar aumento de dados (*data augmentation*) e avaliar redes neurais convolucionais com *Transfer Learning* (ex.: MobileNetV2).

---

## Referências
- DALAL, N.; TRIGGS, B. *Histograms of Oriented Gradients for Human Detection*. IEEE Computer Society Conference on Computer Vision and Pattern Recognition (CVPR), 2005.
- PEDREGOSA, F. et al. *Scikit-learn: Machine Learning in Python*. Journal of Machine Learning Research, v. 12, p. 2825–2830, 2011.
- SRINIVASAN, S. *Fish Species Image Data*. Kaggle. Disponível em: https://www.kaggle.com/datasets/sripaadsrinivasan/fish-species-image-data.
- SWAIN, M. J.; BALLARD, D. H. *Color Indexing*. International Journal of Computer Vision, v. 7, n. 1, p. 11–32, 1991.
