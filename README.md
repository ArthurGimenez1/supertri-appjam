# 🛒 SuperTri - Solução Inteligente para o Varejo

**AppJam Expoagas 2026**

O **SuperTri** é uma aplicação web interativa desenvolvida para resolver um dos maiores pontos de atrito na experiência de compra presencial: o tempo perdido procurando produtos pelos corredores. 

Além de otimizar a jornada do consumidor, a aplicação atua como uma ferramenta estratégica para os varejistas. O sistema permite mapear o comportamento do cliente, identificando quais itens são mais procurados e destacando gargalos — como produtos com alta intenção de busca, mas que acabam não sendo levados, gerando insights imediatos sobre problemas de precificação, ruptura de estoque ou disposição nas gôndolas.

## 🚀 Funcionalidades

* **Lista de Compras Dinâmica:** O usuário pode adicionar produtos manualmente buscando no banco de dados integrado.
* **Demonstrações Rápidas (One-Click):** Botões de "Receitas" ou "Kits" (ex: Lasanha, Faxina, Churrasco) que preenchem a lista automaticamente para fins de demonstração.
* **Roteamento Inteligente:** Calcula o menor caminho passando por todos os itens da lista e finalizando no caixa.
* **Renderização Anti-Sobreposição:** O desenho da rota no mapa respeita estritamente o espaço de circulação (corredores), utilizando setas de direção que não se sobrepõem e marcadores numéricos exatos.
* **Geração de Dados Estratégicos (Visão B2B):** Mapeamento invisível da intenção de busca do usuário vs. conversão real de compra.

## 🧠 Por Baixo dos Panos (A Engenharia)

Este projeto foi construído com **Vanilla JavaScript, HTML5 e CSS3**, e contou com a assistência de Inteligência Artificial para a estruturação, otimização do algoritmo e refinamento do código, garantindo agilidade e alta performance na entrega.

Para o núcleo lógico de roteamento, foi implementada uma versão customizada do **Algoritmo de Dijkstra**. O sistema funciona sobre uma arquitetura de Grafos:
1. **NavMesh (Malha de Navegação):** O chão do supermercado foi mapeado matematicamente em 49 "nós" (vértices) interligados, formando avenidas ortogonais estritas.
2. **Cálculo de Custo:** A distância Euclidiana (hipotenusa) entre os nós é utilizada como peso das arestas.
3. **Distribuição Espacial:** Mais de 40 produtos estão cadastrados no banco de dados, cada um ancorado ao nó de acesso mais próximo no corredor, garantindo que o algoritmo guie o usuário até a prateleira exata.

A interface visual é renderizada dinamicamente utilizando a **HTML5 Canvas API**, desenhando o trajeto frame a frame com base nas coordenadas calculadas pelo algoritmo em tempo real.

## 🛠️ Como Executar

A aplicação é 100% Client-Side. Nenhuma instalação ou servidor complexo é necessário.
1. Acesse o [Link do Projeto publicado no GitHub Pages] *(Nota: Lembre-se de colocar o seu link real aqui)*
2. Adicione produtos pelo campo de texto ou clique em uma das "Demonstrações Rápidas".
3. Clique em "Traçar Rota no Mapa".

---
**Desenvolvido por:**
* Arthur Gimenez dos Santos (RA: 1292512056)
* Contato: arthurgimenez1@hotmail.com
