# From Movies
## [The Monuments Men: Allied Heroes, Nazi Thieves, and the Greatest Treasure Hunt in History](https://www.amazon.com/Monuments-Men-Thieves-Greatest-Treasure/dp/0316240079) Robert M. Edsel with Bret Witter
  - At the same time Adolf Hitler was attempting to take over the western world, his armies were methodically seeking and hoarding the finest art treasures in Europe. The Fuehrer had begun cataloguing the art he planned to collect as well as the art he would destroy: "degenerate" works he despised. In a race against time, behind enemy lines, often unarmed, a special force of American and British museum directors, curators, art historians, and others, called the Monuments Men, risked their lives scouring Europe to prevent the destruction of thousands of years of culture. Focusing on the eleven-month period between D-Day and V-E Day, this fascinating account follows six Monuments Men and their impossible mission to save the world's great art from the Nazis.
  - ISBN-10 ‏ : ‎ 0316240079
  - ISBN-13 ‏ : ‎ 978-0316240079
  - https://www.metmuseum.org/toah/hd/ghnt/hd_ghnt.htm
## Hidden Figures
  - [Frenet–Serret formulas](https://en.wikipedia.org/wiki/Frenet%E2%80%93Serret_formulas) Using the [Gram–Schmidt process](https://en.wikipedia.org/wiki/Gram%E2%80%93Schmidt_process) : Orthogonalization algorithm, over Euclidean space coordination.

```
function [U]=gramschmidt(V)
[n,k] = size(V);
U = zeros(n,k);
U(:,1) = V(:,1)/norm(V(:,1));
for i = 2:k
    U(:,i)=V(:,i);
    for j=1:i-1
        U(:,i)=U(:,i)-(U(:,j)'*U(:,i)) * U(:,j);
    end
    U(:,i) = U(:,i)/norm(U(:,i));
end
end
```
- reference : https://en.wikipedia.org/wiki/Gram%E2%80%93Schmidt_process
- http://readwatchwrite.com/wp-content/uploads/2019/12/23_Screenplay_Hidden-Figures.pdf