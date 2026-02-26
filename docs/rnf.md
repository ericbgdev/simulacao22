## 2. Requisitos Não Funcionais (RNF)

### RNF01 — Tempo de resposta
O sistema deve carregar telas principais em até **2 segundos**.

### RNF02 — Segurança
As senhas devem ser armazenadas usando hash seguro (ex.: bcrypt).

### RNF03 — Compatibilidade
O sistema deve funcionar nos navegadores Chrome, Edge e Firefox.

### RNF04 — Disponibilidade
O sistema deve ficar disponível 99,5% do tempo, excluindo manutenções programadas.

### RNF05 — Escalabilidade
O sistema deve suportar até 5.000 usuários simultâneos sem perda de desempenho.

### RNF06 — Backup automático
O sistema deve realizar backup automático do banco de dados a cada 24 horas.

### RNF07 — Criptografia
Os dados pessoais dos usuários devem ser armazenados de forma criptografada no banco de dados.

### RNF08 — Acessibilidade
O sistema deve seguir as diretrizes WCAG 2.1 para garantir acessibilidade a usuários com deficiência.
