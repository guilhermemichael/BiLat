# Experiência do produto

[← Voltar ao projeto](../README.md)

## Protótipos navegáveis

Os HTMLs são autônomos, disponibilizados para exploração local em navegador. Login, dados e interações simulam a experiência conceitual. O tema institucional tem exemplos responsivos desktop e mobile.

| Perfil | Claro | Escuro |
|---|---|---|
| Voluntário | [Abrir/baixar HTML](../prototipos/voluntario-claro.html) | [Abrir/baixar HTML](../prototipos/voluntario-escuro.html) |
| Instituição | [Abrir/baixar HTML](../prototipos/instituicao-claro.html) | [Abrir/baixar HTML](../prototipos/instituicao-escuro.html) |

### Voluntário

A experiência reúne login, cadastro, Home, perfil, missões e recompensas.

![Home de voluntário](../assets/voluntario-claro.jpg)
![Missões de voluntário](../assets/missoes-voluntario.jpg)

### Instituição

A experiência reúne login, cadastro, Home, perfil, missões, cadastro de missão e custos.

![Home de instituição](../assets/instituicao-claro.jpg)
![Cadastro de missão](../assets/cadastro-missao.jpg)

### Temas e responsividade

<table>
<tr><td align="center">Voluntário · Dark<br><img src="../assets/voluntario-escuro.jpg" width="100%" alt="Home voluntário escuro"></td><td align="center">Instituição · Dark<br><img src="../assets/instituicao-escuro.jpg" width="100%" alt="Home instituição escuro"></td></tr>
<tr><td align="center">Instituição · Mobile light<br><img src="../assets/instituicao-mobile-claro.jpg" width="230" alt="Home institucional mobile clara"></td><td align="center">Instituição · Mobile dark<br><img src="../assets/instituicao-mobile-escuro.jpg" width="230" alt="Home institucional mobile escura"></td></tr>
</table>

## Sitemap

![Sitemap do BiLat](../assets/sitemap.svg)

[Versão editável Draw.io](../assets/sitemap.drawio) · [Imagem de visualização JPG](../assets/sitemap.jpg)

## Wireframe

O wireframe de média fidelidade da Home institucional organiza informações antes da aplicação visual final.

<table><tr><td align="center"><img src="../assets/wireframe-desktop.jpg" alt="Wireframe desktop"><br>Desktop</td><td align="center"><img src="../assets/wireframe-mobile.jpg" width="200" alt="Wireframe mobile"><br>Mobile</td></tr></table>

[Arquivo editável Draw.io](../assets/wireframe-home.drawio) · [Wireframe no Figma](https://www.figma.com/design/qH7oRnuNCVl471uDhzSqkH?node-id=1-2)

## Evidências de validação da prototipação

O relatório incluído no pacote institucional registra testes representativos em Chromium e Playwright, com desktop (1440 × 960 CSS px) e mobile (390 × 844 CSS px), nos temas claro e escuro. Foram reportados 28 estados capturados, 1.218 elementos geométricos comparados entre temas, sem divergências nas verificações estruturais realizadas e sem erros JavaScript observados nesses testes.

As verificações abrangem navegação, filtros, conclusão demonstrativa, notificações, menus e cadastro. Os resultados são referentes aos protótipos, sem auditoria integral de acessibilidade, segurança ou operação em produção.
