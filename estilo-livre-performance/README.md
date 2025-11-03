🧔 Barbearia Estilo Livre — Otimização de Performance e Acessibilidade
📝 Breve descrição do projeto

O projeto Barbearia Estilo Livre é uma página web institucional desenvolvida com HTML5, CSS3 e Bootstrap, apresentando seções como Home, Sobre, Serviços, Depoimentos e Contato.
O foco é oferecer uma experiência moderna, responsiva e de carregamento rápido, com boas práticas de SEO, performance e acessibilidade web.

🚧 Gargalos identificados (análise inicial)

Após a primeira auditoria com Lighthouse (modo Mobile e Desktop), foram detectados os seguintes pontos críticos:

🔹 Performance

Imagens em formato JPEG/PNG sem compressão otimizada.

CSS não minificado, aumentando o tempo de bloqueio de renderização.

Ausência de loading="lazy" em imagens não críticas (abaixo da dobra).

Falta de <link rel="preload"> para a folha de estilos principal.

🔹 Acessibilidade

Ausência do atributo lang no elemento <html>.

Textos e botões com baixo contraste de cor.

Falta de descrição alternativa (alt) em imagens.

Navegação por teclado sem foco visível.

Falta de “skip link” para pular direto ao conteúdo principal.

Estrutura de headings inconsistente (vários h1 ou ordem incorreta).

⚙️ Melhorias aplicadas

Foram aplicadas otimizações técnicas tanto para Performance quanto para Acessibilidade:

🏎️ Performance

Conversão de imagens para WebP (mantendo originais em /img/originals/).

Aplicação de lazy load (loading="lazy") e decoding="async".

Criação de <picture> com WebP + fallback.

Minificação de CSS (estilos.min.css).

Inclusão de <link rel="preload" as="style"> no <head>.

♿ Acessibilidade

Adição de lang="pt-BR" e meta charset / meta viewport.

Inclusão de landmarks semânticos: <header>, <nav>, <main>, <footer>.

Skip link visível no foco (.skip-link) para pular ao conteúdo principal.

Foco visível em elementos interativos (:focus-visible).

Contraste aumentado em texto e botões.

Alt texts adicionados às imagens e role="presentation" em decorativas.

Hierarquia de headings corrigida (um h1, demais h2/h3).

Links externos com rel="noopener noreferrer".

📊 Comparativo antes/depois
Métrica (Mobile)	Antes	Depois	Diferença
Performance	99	100	+1
Acessibilidade	73	96	+23
LCP (s)	1.8	1.5	-0.3
CLS	0.00	0.00	—
TBT (ms)	0	0	—

🔍 O maior ganho veio das melhorias de acessibilidade e semântica, eliminando alertas como “Document language missing”, “Low contrast text”, “Image alt missing” e “No skip link”.

🖼️ Prints dos relatórios
🔸 Antes

🔹 Depois

Os relatórios completos em PDF encontram-se nas pastas docs/before e docs/after.

🧭 Conclusão

Com as otimizações aplicadas, o site atingiu praticamente o máximo em performance e obteve ganho expressivo em acessibilidade.
Agora, a navegação por teclado está funcional, os contrastes atendem aos padrões WCAG 2.1, e a estrutura semântica permite uma melhor interpretação por leitores de tela e mecanismos de busca.