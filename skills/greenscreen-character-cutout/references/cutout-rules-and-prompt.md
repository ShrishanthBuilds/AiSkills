# Cutout Defect Matrix, Review Checklist & Prompt Template

## Five Common Defects & Fixes

| Defect | Cause | Fix |
| :--- | :--- | :--- |
| **Hole in glass/lens** | Dark lenses/glasses/screens reflect green | Enclosed dark regions inside silhouette stay opaque |
| **Floor shadow** | Dark-green/gray shadow under feet | Use green-dominance `(G - max(R, B)) / G`, not just bright green |
| **Soft/jagged edge** | Saved at 720px and scaled up to 4K | Extract & export at full native resolution; inspect at 4K scale |
| **Stray wisps in crevices** | Arm-body shadow pulls green & leaks wisps | Thin closed crevices stay character; large round openings stay transparent |
| **Green fringe** | Backdrop green reflects onto edges | Despill border pixels (or whole body if character has no green) |

## 5-Point QA Review Checklist

1. Any unintended holes inside the character (glass, eyes, mouth)?
2. Any shadow or smudge left under the feet?
3. Are edges smooth at final 4K video size (~1500px)?
4. Any green outline visible against the **dark** background?
5. Does the prop the character holds still match the current script?

## Reusable Prompt Template

```text
Tenho [N] vídeos de personagens 3D sobre fundo verde chapado na pasta [personagens/].
Quero cada um recortado quadro a quadro, com fundo transparente, para entrar num vídeo do Remotion em [4K].
Pare nos pontos marcados com ✋ para eu aprovar.

1. QUADROS: separe cada vídeo em quadros PNG, na resolução cheia. Não reduza.
2. RECORTE: escreva um script em Python que tire o verde de cada quadro e salve em WEBP com transparência (dominância verde, preservar vidro/lente cercado, fresta fina vs vão redondo, remover ilhas soltas, despill na borda).
3. TESTE: rode primeiro só em 3 quadros de um personagem e gere folha claro/escuro + zoom. ✋
4. TODOS: rode nos outros em paralelo (um processo por personagem).
5. CONFERÊNCIA: folha com 6 quadros por personagem no claro e no escuro em tamanho 4K. ✋
6. CENA: coloque cada personagem no Remotion com <Img> a 30 fps em loop.
```
