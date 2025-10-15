# Transformando o Coolify em uma plataforma de hospedagem em nuvem global

## Infraestrutura e escalabilidade globais

Para suportar muitos usuários em várias regiões, é preciso distribuir o
Coolify em múltiplos servidores geograficamente distintos e usar
balanceadores de carga. Por exemplo, implemente vários nós Coolify
(mesmo sistema Linux) em cada região e configure um serviço global de
DNS/Load Balancer (como AWS Route 53 com roteamento geográfico ou AWS
Global Accelerator) para direcionar clientes ao cluster regional mais
próximo[\[1\]](https://docs.aws.amazon.com/whitepapers/latest/real-time-communication-on-aws/cross-region-dns-based-load-balancing-and-failover.html#:~:text=The%20Amazon%20Route%C2%A053%20Traffic%20Flow,or%20distributed%20around%20the%20globe)[\[2\]](https://docs.aws.amazon.com/whitepapers/latest/real-time-communication-on-aws/cross-region-dns-based-load-balancing-and-failover.html#:~:text=To%20reach%20global%20users%20quickly,latency%20of%20your%20TCP%20and).
O Coolify oferece um recurso “Multiple Servers” experimental: pode-se
adicionar todos os servidores ao painel e escolher um servidor principal
para implantar cada app; nas implantações subsequentes, o Coolify copia
automaticamente a imagem Docker para cada nó e executa a aplicação
simultaneamente[\[3\]](https://coolify.io/docs/knowledge-base/server/multiple-servers#:~:text=With%20this%20feature%2C%20You%20could,get%20a%20highly%20available%20application)[\[4\]](https://coolify.io/docs/knowledge-base/server/multiple-servers#:~:text=When%20you%20configure%20,will%20be%20your%20main%20server).
Em seguida, coloque um balanceador de carga na frente (podendo ser DNS
baseado em round-robin, health checks, ou proxy reverso) para repartir o
tráfego. Um modelo recomendado é **“um domínio apontando para múltiplos
servidores”**, onde um único domínio (p.ex. example.com) fica atrás de
um load balancer que distribui requisições para instâncias idênticas em
vários
servidores[\[5\]](https://coolify.io/docs/knowledge-base/internal/scalability#:~:text=,Recommended):

<img src="media/media/rId26.png"
style="width:5.83333in;height:2.67157in" />  
*Figura: Exemplo de arquitetura “um domínio, um balanceador de carga”
com Coolify em múltiplos servidores. O tráfego HTTPS do domínio (à
esquerda) passa pelo load balancer (SSL termination) e é roteado por
round-robin a duas instâncias idênticas da aplicação (Server 1 e 2),
cada uma rodando em seu host com mapeamento de porta. Essa configuração
permite alta disponibilidade e escalabilidade
horizontal[\[5\]](https://coolify.io/docs/knowledge-base/internal/scalability#:~:text=,Recommended).*
Nesta configuração, cada servidor executa a mesma aplicação; o
balanceador garante que os usuários sejam distribuídos entre eles. A
documentação do Coolify confirma que esta abordagem (um domínio em
vários servidores) é fácil de escalar e
gerenciar[\[5\]](https://coolify.io/docs/knowledge-base/internal/scalability#:~:text=,Recommended).
Para suportar ~100 instâncias por região, dimensione cada nó (CPU/RAM)
adequadamente e adicione nós extras conforme a carga cresce.

Para um ambiente verdadeiramente global, repita essa estrutura em cada
região alvo e use DNS mundial. Por exemplo, a AWS recomenda usar o
Route 53 com políticas de roteamento por latência ou
geolocalização[\[1\]](https://docs.aws.amazon.com/whitepapers/latest/real-time-communication-on-aws/cross-region-dns-based-load-balancing-and-failover.html#:~:text=The%20Amazon%20Route%C2%A053%20Traffic%20Flow,or%20distributed%20around%20the%20globe).
Alternativamente, o AWS Global Accelerator fornece IPs estáticos globais
que encaminham tráfego ao endpoint regional mais próximo, monitorando
automaticamente a saúde e fazendo failover em caso de
falhas[\[2\]](https://docs.aws.amazon.com/whitepapers/latest/real-time-communication-on-aws/cross-region-dns-based-load-balancing-and-failover.html#:~:text=To%20reach%20global%20users%20quickly,latency%20of%20your%20TCP%20and).
A figura abaixo ilustra um caso multi-região usando esses serviços:

<img src="media/media/rId29.png"
style="width:5.83333in;height:3.29583in" />  
*Figura: Exemplo de implantação multi-região (alta disponibilidade
global). Em cada região há instâncias idênticas do aplicativo (dentro de
VPCs com AutoScaling, etc.), e um serviço global (AWS Global Accelerator
ou Route 53) recebe todas as requisições dos usuários e as direciona ao
endpoint saudável mais
próximo[\[1\]](https://docs.aws.amazon.com/whitepapers/latest/real-time-communication-on-aws/cross-region-dns-based-load-balancing-and-failover.html#:~:text=The%20Amazon%20Route%C2%A053%20Traffic%20Flow,or%20distributed%20around%20the%20globe)[\[2\]](https://docs.aws.amazon.com/whitepapers/latest/real-time-communication-on-aws/cross-region-dns-based-load-balancing-and-failover.html#:~:text=To%20reach%20global%20users%20quickly,latency%20of%20your%20TCP%20and).
Esse padrão permite que cada região atenda seus usuários locais com
baixa latência e failover entre regiões em caso de falha.* Com Coolify
self-hosted, poder-se-ia adotar estratégia similar: usar balanceamento
de DNS global para apontar clientes ao cluster/região de Coolify mais
próximo, mantendo alta disponibilidade e isolamento regional.

## Multi-inquilino e isolamento de rede/ambiente

Para oferecer **multi-tenancy** segura, isole cada cliente ou equipe em
sua própria área de implantação. No Coolify, isso pode ser feito com
*Teams* e *Projects*. Crie uma equipe distinta para cada cliente (ou
grupo de clientes) e dentro de cada equipe crie projetos/ambientes
separados[\[6\]](https://coolify.io/docs/get-started/concepts#:~:text=Teams)[\[7\]](https://coolify.io/docs/get-started/concepts#:~:text=Projects).
Cada **projeto** agrupa recursos (apps, bancos de dados, serviços) e
pode ter múltiplos **ambientes** (ex.: *dev*, *prod*), garantindo que as
implantações de teste e produção de um cliente não interfiram em
outro[\[8\]](https://coolify.io/docs/get-started/concepts#:~:text=Environments)[\[7\]](https://coolify.io/docs/get-started/concepts#:~:text=Projects).
O Coolify ainda está aprimorando esse recurso, mas já suporta esse
isolamento lógico de usuários e
recursos[\[6\]](https://coolify.io/docs/get-started/concepts#:~:text=Teams).

Para garantir isolamento de **rede** e tráfego, use os *Destinations* do
Coolify. Um *Destination* é essencialmente uma **rede Docker** dedicada
onde as aplicações são
implantadas[\[9\]](https://coolify.io/docs/knowledge-base/destinations/index#:~:text=Destinations%20in%20Coolify%20are%20Docker,and%20networking%20for%20your%20resources).
Ao criar um destino separado para cada tenant (equipe/projeto), cada
aplicação roda em sua própria rede isolada, sem comunicação direta com
redes de outros
tenants[\[9\]](https://coolify.io/docs/knowledge-base/destinations/index#:~:text=Destinations%20in%20Coolify%20are%20Docker,and%20networking%20for%20your%20resources).
Isso significa que os containers de um cliente só enxergam seus próprios
serviços e não podem atingir acidentalmente aplicações de outros
clientes. Cada destino funciona como uma “namespace” de rede
independente para aquele grupo de contêineres.

## Isolamento de recursos e personalização

Para evitar que um tenant consuma todos os recursos da máquina, aplique
**limites de CPU/memória** nos containers Docker. O Docker permite
controlar recursos de contêiner (via flags `--memory`, `--cpus` no
`docker run` ou compose) de forma a restringir CPU e RAM
usados[\[10\]](https://docs.docker.com/engine/containers/resource_constraints/#:~:text=By%20default%2C%20a%20container%20has,the%20possible%20implications%20of%20setting).
Por exemplo, pode-se especificar `--memory=500m` para limitar cada app a
500 MB de memória. Essas configurações usam cgroups do Linux para impor
limites. Se for necessário ainda mais isolamento (por motivos de
segurança ou variabilidade de carga), considere usar máquinas virtuais
ou contêineres em nível de SO (como LXD/LXC) para cada tenant. O Coolify
em si não aplica limites rígidos por padrão (embora exista pedido de
recurso para isso), por isso essa configuração pode ser feita
manualmente ou via orquestrador (por ex.
Kubernetes)[\[10\]](https://docs.docker.com/engine/containers/resource_constraints/#:~:text=By%20default%2C%20a%20container%20has,the%20possible%20implications%20of%20setting).

Como **self-hosted core customizado**, você pode adaptar o código do
Coolify para as necessidades da solução comercial. Por exemplo,
implemente roles e permissões adicionais, wildcard de domínio por
tenant, integração com provedores de identidade, ou automação de CI/CD.
A equipe do Coolify planeja suporte a Kubernetes no
futuro[\[11\]](https://coolify.io/docs/knowledge-base/internal/scalability#:~:text=Kubernetes%20),
o que permitiria usar clusters Kubernetes para cada região e maior
flexibilidade de escalonamento. Enquanto isso, a versão atual suporta
Docker Swarm experimentalmente, que pode ser usada para orquestrar
múltiplos hosts Docker sob o mesmo cluster Coolify.

## Passos práticos recomendados

- **Provisionar infraestrutura regional:** Crie servidores/nós em cada
  região desejada (p.ex. VMs na nuvem). Instale o Coolify em um servidor
  (mestre) e adicione os demais via “Multiple
  Servers”[\[3\]](https://coolify.io/docs/knowledge-base/server/multiple-servers#:~:text=With%20this%20feature%2C%20You%20could,get%20a%20highly%20available%20application)[\[4\]](https://coolify.io/docs/knowledge-base/server/multiple-servers#:~:text=When%20you%20configure%20,will%20be%20your%20main%20server).
  Todos os servidores devem ter arquitetura compatível e acesso ao mesmo
  registry Docker (por ex. registries públicos ou
  privados)[\[12\]](https://coolify.io/docs/knowledge-base/server/multiple-servers#:~:text=Requirements).
  Configure um balanceador global (DNS ou serviço de load balancer) para
  direcionar tráfego aos servidores regionais, conforme as práticas de
  DNS global da
  AWS[\[1\]](https://docs.aws.amazon.com/whitepapers/latest/real-time-communication-on-aws/cross-region-dns-based-load-balancing-and-failover.html#:~:text=The%20Amazon%20Route%C2%A053%20Traffic%20Flow,or%20distributed%20around%20the%20globe)[\[2\]](https://docs.aws.amazon.com/whitepapers/latest/real-time-communication-on-aws/cross-region-dns-based-load-balancing-and-failover.html#:~:text=To%20reach%20global%20users%20quickly,latency%20of%20your%20TCP%20and).
- **Configurar multi-tenancy (usuários/equipes):** No painel do Coolify,
  crie usuários e **equipes** (teams) separados para cada cliente.
  Dentro de cada equipe, crie projetos com ambientes próprios
  (desenvolvimento, produção
  etc.)[\[8\]](https://coolify.io/docs/get-started/concepts#:~:text=Environments)[\[7\]](https://coolify.io/docs/get-started/concepts#:~:text=Projects).
  Isso garante que variáveis de ambiente, domínios e serviços de cada
  cliente fiquem isolados de outros.
- **Isolar redes com Destinations:** Para cada projeto/ambiente, crie um
  *Destination* no Coolify (rede Docker
  dedicada)[\[9\]](https://coolify.io/docs/knowledge-base/destinations/index#:~:text=Destinations%20in%20Coolify%20are%20Docker,and%20networking%20for%20your%20resources).
  Ao implantar apps nesse destino, o tráfego interno fica restrito a
  aquela rede isolada. Repita para cada tenant, assegurando que não haja
  comunicação indevida entre eles.
- **Aplicar limites de recursos:** Ao definir serviços (via Docker
  Compose ou CLI) especifique flags de recursos de contêiner (p.ex.
  `deploy.resources` no compose ou `--memory --cpus` no run). Isso
  impede que aplicações de um usuário esgotem CPU/RAM do
  servidor[\[10\]](https://docs.docker.com/engine/containers/resource_constraints/#:~:text=By%20default%2C%20a%20container%20has,the%20possible%20implications%20of%20setting).
  Monitore o uso de recursos para ajustar essas cotas conforme
  necessário.
- **Automação e CI/CD:** Utilize pipelines (GitHub Actions, GitLab CI
  etc.) para automatizar build e push de imagens Docker. Configure o
  Coolify para usar um registry compartilhado, assim todo servidor puxa
  a mesma imagem
  atualizada[\[12\]](https://coolify.io/docs/knowledge-base/server/multiple-servers#:~:text=Requirements).
  Implemente backup periódico dos dados (databases, volumes) e
  notificações/healthchecks para cada serviço.
- **Monitoramento e HA:** Habilite health checks nas aplicações
  implantadas. O próprio Coolify mostra logs e status, mas considere
  soluções externas (Prometheus, Grafana, CloudWatch) para monitorar
  performance dos containers. Em modo multi-servidor, lembre-se que
  reiniciar/reenviar uma aplicação replica a ação em todos os
  nós[\[4\]](https://coolify.io/docs/knowledge-base/server/multiple-servers#:~:text=When%20you%20configure%20,will%20be%20your%20main%20server),
  garantindo tolerância a falhas. Configure firewalls nos hosts para só
  aceitar tráfego via o balanceador (conforme
  recomendado)[\[5\]](https://coolify.io/docs/knowledge-base/internal/scalability#:~:text=,Recommended).

Seguindo esses passos – provisionando várias instâncias regionais,
isolando rede e recursos com Docker/Coolify, e usando automação de
infraestrutura – você criará uma plataforma PaaS global, multi-tenant e
escalável baseada no core do Coolify. Todas as ações citadas acima estão
baseadas na documentação oficial do Coolify e boas práticas de
infraestrutura em
nuvem[\[5\]](https://coolify.io/docs/knowledge-base/internal/scalability#:~:text=,Recommended)[\[3\]](https://coolify.io/docs/knowledge-base/server/multiple-servers#:~:text=With%20this%20feature%2C%20You%20could,get%20a%20highly%20available%20application)[\[9\]](https://coolify.io/docs/knowledge-base/destinations/index#:~:text=Destinations%20in%20Coolify%20are%20Docker,and%20networking%20for%20your%20resources)[\[10\]](https://docs.docker.com/engine/containers/resource_constraints/#:~:text=By%20default%2C%20a%20container%20has,the%20possible%20implications%20of%20setting).

**Fontes:** Documentação e discussões do Coolify (destinations,
múltiplos servidores, conceitos de
equipes/projetos)[\[9\]](https://coolify.io/docs/knowledge-base/destinations/index#:~:text=Destinations%20in%20Coolify%20are%20Docker,and%20networking%20for%20your%20resources)[\[3\]](https://coolify.io/docs/knowledge-base/server/multiple-servers#:~:text=With%20this%20feature%2C%20You%20could,get%20a%20highly%20available%20application)[\[8\]](https://coolify.io/docs/get-started/concepts#:~:text=Environments),
documentação Docker (limites de
recurso)[\[10\]](https://docs.docker.com/engine/containers/resource_constraints/#:~:text=By%20default%2C%20a%20container%20has,the%20possible%20implications%20of%20setting),
e whitepapers de AWS para balanceamento
global[\[1\]](https://docs.aws.amazon.com/whitepapers/latest/real-time-communication-on-aws/cross-region-dns-based-load-balancing-and-failover.html#:~:text=The%20Amazon%20Route%C2%A053%20Traffic%20Flow,or%20distributed%20around%20the%20globe)[\[2\]](https://docs.aws.amazon.com/whitepapers/latest/real-time-communication-on-aws/cross-region-dns-based-load-balancing-and-failover.html#:~:text=To%20reach%20global%20users%20quickly,latency%20of%20your%20TCP%20and),
entre outros. Cada item acima foi adaptado para uma implantação
comercial self-hosted, seguindo as recomendações dos desenvolvedores do
Coolify.

------------------------------------------------------------------------

[\[1\]](https://docs.aws.amazon.com/whitepapers/latest/real-time-communication-on-aws/cross-region-dns-based-load-balancing-and-failover.html#:~:text=The%20Amazon%20Route%C2%A053%20Traffic%20Flow,or%20distributed%20around%20the%20globe)
[\[2\]](https://docs.aws.amazon.com/whitepapers/latest/real-time-communication-on-aws/cross-region-dns-based-load-balancing-and-failover.html#:~:text=To%20reach%20global%20users%20quickly,latency%20of%20your%20TCP%20and)
Cross-Region DNS-based load balancing and failover - Real-Time
Communication on AWS

<https://docs.aws.amazon.com/whitepapers/latest/real-time-communication-on-aws/cross-region-dns-based-load-balancing-and-failover.html>

[\[3\]](https://coolify.io/docs/knowledge-base/server/multiple-servers#:~:text=With%20this%20feature%2C%20You%20could,get%20a%20highly%20available%20application)
[\[4\]](https://coolify.io/docs/knowledge-base/server/multiple-servers#:~:text=When%20you%20configure%20,will%20be%20your%20main%20server)
[\[12\]](https://coolify.io/docs/knowledge-base/server/multiple-servers#:~:text=Requirements)
Multiple Servers \| Coolify Docs

<https://coolify.io/docs/knowledge-base/server/multiple-servers>

[\[5\]](https://coolify.io/docs/knowledge-base/internal/scalability#:~:text=,Recommended)
[\[11\]](https://coolify.io/docs/knowledge-base/internal/scalability#:~:text=Kubernetes%20)
Scalability \| Coolify Docs

<https://coolify.io/docs/knowledge-base/internal/scalability>

[\[6\]](https://coolify.io/docs/get-started/concepts#:~:text=Teams)
[\[7\]](https://coolify.io/docs/get-started/concepts#:~:text=Projects)
[\[8\]](https://coolify.io/docs/get-started/concepts#:~:text=Environments)
Coolify Concepts \| Coolify Docs

<https://coolify.io/docs/get-started/concepts>

[\[9\]](https://coolify.io/docs/knowledge-base/destinations/index#:~:text=Destinations%20in%20Coolify%20are%20Docker,and%20networking%20for%20your%20resources)
Destinations \| Coolify Docs

<https://coolify.io/docs/knowledge-base/destinations/index>

[\[10\]](https://docs.docker.com/engine/containers/resource_constraints/#:~:text=By%20default%2C%20a%20container%20has,the%20possible%20implications%20of%20setting)
Resource constraints \| Docker Docs

<https://docs.docker.com/engine/containers/resource_constraints/>
