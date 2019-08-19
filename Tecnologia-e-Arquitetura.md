Nesta seção será abordada a stack tecnológica utilizada no sistema e sua arquitetura.

## Stack Tecnológica

O projeto é desenvolvido utilizando a linguagem de programação Java e seus componentes para construção de aplicações web, popularmente conhecida como JavaEE.

As principais tecnologias utilizadas são: 

### Frontend

* JSF 2.3
* Primefaces 7 (com tema padrão, Omega)
* [AdminLTE](https://github.com/ColorlibHQ/AdminLTE) 2.4 (apenas para o layout e estilo)
* Omnifaces 3.2

### Backend

* JavaEE 8
* Hibernate 5 
* Deltaspike 1.9
* [ShiroEE](https://github.com/arthurgregorio/shiro-ee) 1.5

### Runtime

* Java versão 11 ou superior
* Servidor de aplicação Wildfly 16 ou superior
* Banco de dados PostgreSQL versão 10 ou superior

## Arquiteutra

A arquitetura base utilizada pode ser encontrada neste [outro projeto open-source](https://github.com/arthurgregorio/library), também de minha autoria. O Library basicamente representa uma versão limpa (sem as funcionalidades financeiras) do webBudget.