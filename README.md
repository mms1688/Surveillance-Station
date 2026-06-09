Aviso Legal (Disclaimer)

Este projeto foi desenvolvido exclusivamente para fins de pesquisa, estudo e intercâmbio de conhecimento técnico, com o objetivo de analisar mecanismos de licenciamento e proteção de software sob uma perspectiva acadêmica.

Declaração Importante
Este material destina-se exclusivamente a fins educacionais, de pesquisa e aprendizado técnico, não devendo ser utilizado para atividades ilegais, violação de direitos autorais, obtenção indevida de licenças, uso comercial não autorizado ou qualquer outra finalidade que contrarie a legislação vigente.
A disponibilização deste conteúdo não constitui incentivo, recomendação ou promoção de práticas destinadas a contornar sistemas de licenciamento, proteção de software ou restrições impostas pelos respectivos fabricantes.
O usuário é integralmente responsável por garantir que possui todas as autorizações, licenças e permissões necessárias antes de realizar qualquer procedimento relacionado ao software mencionado neste projeto.
Os autores, colaboradores e mantenedores deste projeto não assumem qualquer responsabilidade por danos diretos ou indiretos, perdas financeiras, interrupções de serviço, sanções legais ou quaisquer outras consequências decorrentes do uso, interpretação ou aplicação das informações aqui apresentadas.
O uso deste material deve ocorrer em estrita conformidade com as leis locais, nacionais e internacionais aplicáveis, bem como com os termos de uso e contratos de licença estabelecidos pelos respectivos fornecedores de software.

Limitação de Responsabilidade
Ao utilizar este projeto, o usuário reconhece que o faz por sua própria conta e risco, assumindo total responsabilidade por suas ações e por eventuais consequências técnicas, legais ou financeiras decorrentes de sua utilização.

Sobre o Projeto

Este repositório reúne estudos, análises e experimentos relacionados ao funcionamento interno do sistema de licenciamento do Surveillance Station, documentando aspectos técnicos observados durante o processo de pesquisa e desenvolvimento.

O conteúdo é disponibilizado para fins educacionais e de estudo, visando contribuir para a compreensão de arquiteturas de software, mecanismos de autenticação, validação de licenças e integração com sistemas de gerenciamento de vídeo (VMS).

## Download [Surveillance Station](https://archive.synology.com/download/Package/SurveillanceStation)

---
### 破解授权 Crack License
- Online:
```shell
# 1. 普通 Normal
curl -fsSL https://raw.githubusercontent.com/ohyeah521/Surveillance-Station/main/activated.sh | bash
# 2. 使用github代理(可自行更换代理, 注意结尾的/) Using github proxy (Please replace the proxy address yourself)
export GPROXY=https://gh-proxy.org/
curl -fsSL ${GPROXY:-}https://raw.githubusercontent.com/ohyeah521/Surveillance-Station/main/activated.sh  | bash
export GPROXY=
# 3. 使用 http(s)/socks5 代理(请自行更换代理地址) Using http(s)/socks5 proxy (Please replace the proxy address yourself)
export CPROXY=http://username:password@192.168.20.1:7890
curl -fsSL -x ${CPROXY:+-x ${CPROXY}} https://raw.githubusercontent.com/ohyeah521/Surveillance-Station/main/activated.sh  | bash
export CPROXY=
```
- Offline:
```shell
# 1. Download https://github.com/ohyeah521/Surveillance-Station/archive/refs/heads/main.zip
# 2. Unload to your DSM system.
unzip Surveillance-Station-main.zip
cd Surveillance-Station-main
chmod +x activated.sh
./activated.sh 
```

---
### 恢复授权 Restore License
- Online:
```shell
# 1. 普通 Normal
curl -fsSL https://raw.githubusercontent.com/ohyeah521/Surveillance-Station/main/activated.sh | bash -s -- -r
# 2. 使用 github 代理(可自行更换代理, 注意结尾的/) Using github proxy (Please replace the proxy address yourself)
export GPROXY=https://gh-proxy.org/
curl -fsSL ${GPROXY:-}https://raw.githubusercontent.com/ohyeah521/Surveillance-Station/main/activated.sh | bash -s -- -r
export GPROXY=
# 3. 使用 http(s)/socks5 代理(请自行更换代理地址) Using http(s)/socks5 proxy (Please replace the proxy address yourself)
export CPROXY=http://username:password@192.168.20.1:7890
curl -fsSL ${CPROXY:+-x ${CPROXY}} https://raw.githubusercontent.com/ohyeah521/Surveillance-Station/main/activated.sh | bash -s -- -r
export CPROXY=
```
- Offline:
```shell
# 1. Download https://github.com/ohyeah521/Surveillance-Station/archive/refs/heads/main.zip
# 2. Unload to your DSM system.
unzip Surveillance-Station-main.zip
cd Surveillance-Station-main
chmod +x activated.sh
./activated.sh -r
```

---
### 破解60授权
![License](https://raw.githubusercontent.com/ohyeah521/Surveillance-Station/main/img/crack_license.png)



