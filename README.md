# Reaction Time Lab

> **🌐 Acesse o site: [https://reactiontrainer.vercel.app/](https://reactiontrainer.vercel.app/)**

Um treinador interativo para praticar e acompanhar o tempo de reação em tarefas simples, de escolha e de inibição de resposta. O projeto é uma página HTML independente, sem instalação ou dependências.

## Como usar

1. Abra o [site](https://reactiontrainer.vercel.app/) ou abra `choice-reaction-trainer.html` em um navegador atualizado.
2. Escolha o tipo de tarefa e ajuste as opções do bloco.
3. Clique em **Start Block** e siga as instruções exibidas.
4. Ao terminar, consulte as métricas e os blocos salvos. Use **Download All Data** para exportar os dados em JSON.

## Tipos de tarefa

- **Simple reaction:** responda ao alvo com clique esquerdo.
- **2-choice reaction:** identifique um de dois sinais e escolha entre clique esquerdo e direito.
- **3-choice reaction:** identifique um de três sinais e escolha entre clique esquerdo, clique direito e a tecla **Q**.
- **3-choice + no-go:** use as três respostas da tarefa de 3 escolhas e não responda ao sinal **NO-GO**.
- **Go / no-go:** responda ao sinal **GO** e não responda ao sinal **NO-GO**.

As opções incluem sinais visuais, sonoros ou combinados; blocos de 25, 50 ou 100 tentativas; tentativas de aquecimento; intervalo fixo ou variável entre sinais; mapeamento padrão ou alternativo; frequência de NO-GO; e limite de tempo para responder. A legenda mostra a associação entre cada sinal e a resposta esperada. Os sinais ativos são distribuídos de forma equilibrada; quando a quantidade não permite uma divisão exata, alguns podem aparecer uma vez a mais.

## Métricas e dados

O painel apresenta média, mediana, desvio-padrão, intervalo interquartil, percentis 10–90, distribuição dos tempos, comparação entre a primeira e a segunda metade do bloco, precisão por sinal, falsos alarmes e outros erros. As tentativas de aquecimento ficam fora das métricas do bloco pontuado.

Os erros — como resposta incorreta, antecipada, falso alarme ou ausência de resposta dentro do prazo — são registrados e permitem tentar novamente sem avançar a tentativa pontuada. As respostas corretas e as inibições corretas completam as tentativas.

Os dados são salvos no armazenamento local do navegador e incluem a configuração, a sequência de sinais, resultados por tentativa, tempos de reação e eventos registrados. **Download All Data** baixa o histórico salvo em JSON. Os dados permanecem naquele navegador e perfil; limpar os dados do site ou usar outro dispositivo/navegador pode torná-los indisponíveis. Exporte o arquivo JSON para manter uma cópia.

## Limitações

Este projeto é uma ferramenta de prática e comparação pessoal, não um teste clínico, diagnóstico ou instrumento calibrado. Os resultados também dependem do dispositivo, navegador, tela, áudio e método de resposta. Para comparar blocos, mantenha essas condições e as configurações iguais.
