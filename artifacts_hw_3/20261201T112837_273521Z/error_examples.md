##### label conflict - id=5939

> Choking Hazard Prompts Recall Of Kraft Cheese Singles http://t.co/nJLqRqcnL9

наблюдение: target=1, pred=0, fold=3, proba=0.264, threshold=0.44, OOV=0.588. признаки в сторону ошибочного класса: word: hazard (-0.273); word: choking (-0.070); word: choking hazard (-0.070); char:  ch (-0.044); char: ll  (-0.028).

возможная причина: одинаковое очищенное представление имеет разные метки; возможны неоднозначность разметки или потеря смысла при очистке. модель на одинаковом представлении не может различить такие объекты.

##### near threshold - id=9823

> Photo: lavenderpoetrycafe: The Forgotten History of Sexual Trauma Hysteria was an affliction seen primarily... http://t.co/U2eS0Uk1u3

наблюдение: target=1, pred=0, fold=2, proba=0.398, threshold=0.42, OOV=0.552. признаки в сторону ошибочного класса: word: was an (-0.152); word: photo (-0.109); word: seen (-0.081); word: an (-0.032); word: sexual (-0.030).

возможная причина: вероятность близка к порогу (разница ≤ 0.05); небольшое изменение признаков или порога могло изменить класс. возможны неоднозначный контекст или конкурирующие признаки.

##### high OOV - id=2257

> Beat the #heat. Today only Kill Cliff Free Fall $2. Pick up a #cold drink today after the #tough #crossfit... http://t.co/QaMwoJYahq

наблюдение: target=0, pred=1, fold=4, proba=0.600, threshold=0.43, OOV=0.432. признаки в сторону ошибочного класса: word: heat (+0.165); word: after (+0.107); word: after the (+0.104); word: today (+0.102); word: today after (+0.061).

возможная причина: ≥ 25% словесных уни-/биграмм отсутствуют в словаре train. возможна нехватка лексического сигнала даже с символьным блоком; OOV также зависит от min_df.

##### other FP - id=6159

> Patience Jonathan On The Move To Hijack APC In BayelsaåÊState http://t.co/Vh8QtbyPZt

наблюдение: target=0, pred=1, fold=1, proba=0.573, threshold=0.43, OOV=0.174. признаки в сторону ошибочного класса: word: in (+0.192); word: jonathan (+0.080); word: state (+0.071); word: patience jonathan (+0.063); char:  in  (+0.043).

возможная причина: модель приняла текст класса 0 за сообщение о ЧС. проверяем гипотезу о переносном смысле, совпадении лексики с новостями или неоднозначности разметки по тексту и положительным вкладам.

##### other FN - id=4388

> @DArchambau THX for your great encouragement and for RT of NEW VIDEO http://t.co/cybKsXHF7d The Coming Apocalyptic US Earthquake &amp; Tsunami

наблюдение: target=1, pred=0, fold=4, proba=0.264, threshold=0.43, OOV=0.143. признаки в сторону ошибочного класса: word: new (-0.199); word: your (-0.111); word: video (-0.059); word: video url (-0.054); word: great (-0.052).

возможная причина: модель пропустила сообщение класса 1. возможны косвенное описание события, недостаточный контекст или перевес признаков класса 0; сверяем с текстом и отрицательными вкладами.