Binnen LaTeX kan een matrix gemaakt worden. dit kan met behulp van de `\begin{matrix}` en `\end{matrix}` tags die om de tekst van de matrix heen gezet worden. 

De inhoud van de matrix wordt aangeven door `&` tussen de waardes op dezelfde rij te zetten en `\\` om een nieuwe rij te beginnen:

```
$$
\begin{matrix}
a & b \\
c & d
\end{matrix}
$$
```

Resultaat:

$$
\begin{matrix}
a & b \\
c & d
\end{matrix}
$$

Ook zijn er verschillende soorten scheidingstekens mogelijk. deze zijn te selecteren door de start en end tags aan te passen:

```
$$
\begin{Bmatrix}
a & b \\
c & d
\end{Bmatrix}
$$
```

Resultaat:

$$
\begin{Bmatrix}
a & b \\
c & d
\end{Bmatrix}
$$

![image](https://github.com/Windesheim-HBO-ICT/Leertaken/assets/113350398/a71eb476-c522-49ba-82fa-7951e3c6a93e)

## Inline matrix

Voor kleine matrixes is het ook mogelijk om `{smallmatrix}` te gebruiken. deze matrix past binnen regels tekst:

```
De matrix is: $\begin{smallmatrix} a & b \\ c & d \end{smallmatrix}$
```

Resultaat:

De matrix is: $\begin{smallmatrix} a & b \\ c & d \end{smallmatrix}$

net zoals bij normale matrixes kunnen p, b, B, v en V hiervoor gezet worden om scheidingstekens toe te voegen.

![image](https://github.com/Windesheim-HBO-ICT/Leertaken/assets/113350398/ef049b8d-16d2-42d2-9201-958f7a83bd62)

> Leesbaarheid smallmatrix \
> smallmatrix is niet altijd goed leesbaar, probeer hier voor slechtziende gebruikers rekening mee te houden.

## Eigen scheidingstekens

Het is ook mogelijk een (small)matrix te maken met zelfgekozen scheidingstekens. deze kunnen toegevoegd worden aan een normale matrix door deze te omringen met de `\left\scheidingsteken` en `\right\scheidingsteken` tags, deze mogen ook verschillende scheidingstekens hebben zoals in dit voorbeeld:

```
$$
\left\langle\begin{matrix}
a & b & c\\
d & e & f
\end{matrix}\right\rceil
$$
```

Resultaat:

$$
\left\langle\begin{matrix}
a & b & c\\
d & e & f
\end{matrix}\right\rceil
$$

![image](https://github.com/Windesheim-HBO-ICT/Leertaken/assets/113350398/13e9c805-13e5-4299-8223-cdccdbaa31e9)

