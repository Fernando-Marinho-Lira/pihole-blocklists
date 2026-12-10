<p align="center">
  <img src="pihol.png" alt="Projeto Pi-hole DNS Blocklists" width="650">
</p>

# Pi-hole Blocklists

## Listas personalizadas de bloqueio DNS

Projeto desenvolvido para fortalecer a segurança, o controle de acesso e a filtragem de conteúdo em redes utilizando o **Pi-hole**, uma solução de DNS Sinkhole que atua como filtro de consultas DNS.

O repositório reúne listas personalizadas de domínios para bloqueio, organizadas por categorias, facilitando a administração, a manutenção e a aplicação de políticas de filtragem em ambientes de rede.

## O que o projeto contém

- **Jogos de azar e apostas:** domínios relacionados a plataformas de apostas e jogos de azar.
- **Games:** domínios de jogos e plataformas de distribuição de conteúdo.
- **Redes sociais:** domínios relacionados a plataformas sociais.
- **Publicidade e rastreadores:** domínios associados a anúncios, telemetria e rastreamento.
- **Listas categorizadas:** arquivos independentes por categoria, facilitando a manutenção e a atualização das regras.

## Aspectos técnicos — Pi-hole DNS

O Pi-hole funciona como um serviço de filtragem DNS (DNS Sinkhole). Os dispositivos da rede enviam suas consultas DNS ao resolvedor configurado; o Pi-hole compara os domínios solicitados com as listas de bloqueio e aplica as regras correspondentes.

Quando um domínio corresponde a uma regra de bloqueio, o Pi-hole responde de forma a impedir sua resolução para o destino bloqueado. Assim, a filtragem ocorre no nível DNS, antes que a aplicação estabeleça uma conexão com aquele domínio.

### Principais benefícios

- Redução de consultas a domínios indesejados.
- Bloqueio de publicidade e rastreadores conhecidos.
- Controle de acesso por categoria.
- Visibilidade centralizada das consultas DNS da rede.
- Aplicação consistente de políticas de filtragem aos dispositivos que utilizam o Pi-hole.

> **Observação:** o bloqueio por DNS atua sobre nomes de domínio. Ele não substitui firewall, controle de aplicações ou outras camadas de segurança, e não impede necessariamente o acesso quando um serviço utiliza outros domínios, endereços IP diretos ou mecanismos alternativos de resolução DNS.

## Áreas de conhecimento aplicadas

Infraestrutura de TI · Redes de computadores · Linux · DNS · Segurança da informação · Administração de serviços.

---

**Repositório:** [Fernando-Marinho-Lira/pihole-blocklists](https://github.com/Fernando-Marinho-Lira/pihole-blocklists)

