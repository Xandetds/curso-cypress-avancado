<h1 align="center">Cypress Avançado — Escola TAT</h1>

<p align="center">
  <img src="https://img.shields.io/badge/STATUS-CONCLUÍDO-black?style=for-the-badge&logoColor=white" alt="Status" />
  <img src="https://img.shields.io/badge/FRAMEWORK-CYPRESS-black?style=for-the-badge&logo=cypress&logoColor=white" alt="Cypress" />
</p>

---

<h2 style="border-bottom: none; padding-bottom: 0; text-align: center;">Sobre o Projeto</h2>

<p align="center">
Repositório com os testes desenvolvidos durante o curso avançado de Cypress da <strong>Escola Talking About Testing</strong>. O objetivo foi ir além do básico e aprender a escrever testes robustos, independentes e livres de flakiness, cobrindo cenários reais de aplicações web.
</p>

<p align="center">
Os testes foram escritos contra a aplicação <strong>Hacker Stories</strong> — <a href="https://wlsf82-hacker-stories.web.app/">wlsf82-hacker-stories.web.app</a>, consumindo tanto a API real do Hacker News quanto respostas mockadas via <code>cy.intercept()</code>, o que permitiu testar o frontend de forma isolada do backend.
</p>

---

<h2 style="border-bottom: none; padding-bottom: 0; text-align: center;">O que foi praticado</h2>

<p align="center">
  • <strong>Testes 100% flakiness-free:</strong> Estratégias para eliminar instabilidade nos testes.<br>
  • <strong>Simulação de erros:</strong> Interceptação de requisições para forçar erros de servidor e de rede.<br>
  • <strong>Mock de API:</strong> Uso de fixtures para testar o frontend independente do backend.<br>
  • <strong>Organização por contexto:</strong> Estrutura de testes com <code>context()</code> e <code>beforeEach()</code> aninhados.<br>
  • <strong>Seletores legíveis:</strong> Boas práticas para selecionar elementos de forma específica e estável.<br>
  • <strong>Testes como usuário real:</strong> Simulação de interações reais com a interface.<br>
  • <strong>Comandos reutilizáveis:</strong> Simplificação de ações repetitivas ao longo da suite.
</p>

---

<h2 style="border-bottom: none; padding-bottom: 0; text-align: center;">Stack Tecnológica</h2>

<p align="center">
  <img src="https://img.shields.io/badge/Cypress-000000?style=for-the-badge&logo=cypress&logoColor=white" alt="Cypress" />
  <img src="https://img.shields.io/badge/JavaScript-000000?style=for-the-badge&logo=javascript&logoColor=white" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Node.js-000000?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js" />
</p>

---

<h2 style="border-bottom: none; padding-bottom: 0; text-align: center;">Pré-requisitos</h2>

<p align="center">
  • Git 2.26.2 ou mais recente<br>
  • Node.js 14.15.4 ou mais recente<br>
  • NPM 6.14.11 ou mais recente
</p>

---

<h2 style="border-bottom: none; padding-bottom: 0; text-align: center;">Como executar</h2>

```bash
npm install
npx cypress open
```

---

<h2 style="border-bottom: none; padding-bottom: 0; text-align: center;">Certificado</h2>

<p align="center">
  <img src="./certificado.jpg" alt="Certificado de conclusão" width="700" />
</p>

---

<p align="center">
Desenvolvido por <a href="https://github.com/Xandetds">Alexandre Tibes</a>.
</p>
