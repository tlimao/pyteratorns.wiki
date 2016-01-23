# Metodologia de Trabalho no Git

O Framework (pyteratorns) básico estará na master. A partir do master temos duas possibilidades:

* Criar uma branch para correção de bugs e implementação de features;
* Criar uma branch para desenvolvimento de um jogo em si.

É possivel que existam jogos que requeiram recursos muito especializados, nesses casos seria interessante criar branches de features para esses jogos de tal forma que a feature possa ser mergeada com “facilidade” em qualquer outra branch que estejamos desenvolvendo, por exemplo: Imagine uma solução de interação personalizada, tipo um zoom de clusterização, não serão todos os jogos que precisarão disso, logo não é interessante incluir isso na master. Mas imagine que surja um outro jogo que necessite, nesse caso basta fazer um merge da branch desse jogo com a branch que implementa o feature de zoom.

![](workflow-url)

Toda Feature que por ventura seja julgada crucial ou com alta reutilização será incorporada a master, neste casos, essas features serão chamadas de core features.
