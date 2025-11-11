# IML 3.1 - Prática com CNNs

Solução em notebook para classificação de imagens (logos) utilizando CNNs em Keras/TensorFlow. O notebook foi projetado para execução no Google Colab.

## Arquivos principais

- `IML_3_1_CNNs.ipynb`: notebook com toda a solução (preparo de dados, modelo, treino, avaliação e exportação).

## Dataset

- Fonte: `https://www.kaggle.com/datasets/kmkarakaya/logos-bk-kfc-mcdonald-starbucks-subway-none`
- Classes: Burger King, KFC, McDonald’s, Starbucks, Subway e `none`.

Estrutura esperada após extração (exemplo):

```
datasets/
  logos/
    BurgerKing/
      img1.jpg
      ...
    KFC/
    McDonalds/
    Starbucks/
    Subway/
    none/
```

## Execução recomendada (Google Colab)

1. Abra `https://colab.research.google.com/` e carregue o arquivo `IML_3_1_CNNs.ipynb`.
2. Na seção “Ambiente e dependências”, execute a célula de instalação (descomentar `%pip` se necessário).
3. Na seção “Acesso aos dados”, escolha uma das opções:
   - Kaggle API (recomendado): faça upload do `kaggle.json`, mova para `~/.kaggle/`, defina permissão `600`, baixe e extraia o dataset para `datasets/logos`.
   - Upload manual: envie o zip do dataset para o Colab e extraia manualmente para `datasets/logos`.
4. Confirme que `datasets/logos` existe e contém subpastas por classe.
5. Execute as células na ordem: Preparação dos Dados → Modelo → Treino → Avaliação.
6. Opcional: salve artefatos (modelo `.keras` e `classes.txt`) gerados em `artifacts/`.

## Dependências principais

- Python 3.9+ (no Colab, já disponível)
- TensorFlow 2.x
- Keras (integrado ao TensorFlow)
- scikit-learn, seaborn, matplotlib, pandas
- kaggle (para baixar dados via API no Colab)

Exemplo de instalação no Colab (já incluído comentado no notebook):

```
%pip -q install -U kaggle tensorflow seaborn scikit-learn matplotlib pandas ipywidgets
```

## Treino e avaliação

- O notebook cria splits determinísticos (train/val/test) e pipelines `tf.data` com normalização e data augmentation.
- Modelo baseline: CNN com 3 blocos convolucionais e cabeça densa, otimizador Adam, `categorical_crossentropy` e métrica `accuracy`.
- Callbacks: EarlyStopping (com restore_best_weights) e ReduceLROnPlateau.
- Métricas: acurácia em teste, relatório de classificação e matriz de confusão.

## Entrega

Conforme o enunciado, a entrega é o link do Google Colab com o notebook contendo código e metodologia. Após executar e validar, gere o link compartilhável do Colab e envie na plataforma da disciplina.

## Observações

- Caso o diretório `datasets/logos` não exista, as células de preparação e treino não serão executadas; execute a etapa de download/extração antes.
- Ajuste `IMG_SIZE`, `BATCH_SIZE` e `EPOCHS` no notebook conforme recursos disponíveis.
- Para melhor desempenho/nota, você pode experimentar arquiteturas mais profundas, regularização adicional ou transferência de aprendizado (ex.: MobileNetV2, EfficientNet) mantendo a estrutura do notebook.


