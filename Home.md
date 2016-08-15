# LYSA Solution

<a href="https://twitter.com/Eih3Prog" target="_blank"><img src="https://img.shields.io/twitter/follow/shields_io.svg?style=social&label=Follow"></a>&nbsp;&nbsp;[![Licence GPL](http://img.shields.io/badge/license-GPL-yellow.svg)](http://www.gnu.org/licenses/quick-guide-gplv3.fr.html)&nbsp;&nbsp;<img src="https://img.shields.io/badge/statut-%20in%20progress-brightgreen.svg"/>&nbsp;&nbsp;<img src="https://img.shields.io/badge/author-Eih3-orange.svg"></a>

## SOMMAIRE

- [Introduction](#introduction)
- [Des solutions existantes](#des-solutions-existantes)
- [Technologies utilisées](#technologies-utilisées)
- [Fonctionnements](#fonctionnements)
   - [Client](#client)
   - [Serveur](#serveur)

## Introduction

**LYSA** est une plateforme **WEB** pour l'Internet des Objets (**IOT**). Le but de ce système est de fournir une interface agréable et intuitive pour la gestion d'objets. Ces derniers sont en fait des capteurs, des actionneurs ou tout type d'objets connectés qui nécessite un suivi. **LYSA** utilise la technologie **GSM** pour garantir un accès mondial à vos objets. Ne perdez plus votre temps à chercher des solutions compliquées pour vos objets connectés - **LYSA** est fait pour vous !

Le nom **LYSA** est l'acronyme de **Link Your Sensors Anywhere**. C'est un des points fort de cette solution, la possibilité d'avoir un accès à vos objets, où qu'ils soient dans le monde. La seule condition à respecter est que votre objet doit être connecté au réseau **GSM**. 

> Plateforme simple et intuitive.  
> Solutions sécurisée et rapide.  
> **LYSA** est entièrement *Open Source*.               
> Me contacter : eih3.prog@outlook.fr

## Des solutions existantes

Il existe de multiples entreprises qui travaillent sur la gestion des objets connectés. Je vais vous citer quelques solutions existantes : 

Une des plus connue est <a href="http://www.sigfox.com/fr" target="_blank">Sigfox</a>. Cette solution est adapté pour les professionnels et les entreprises car le coût d'un module *Sigfox* s'élève à près de 80€. En revanche, pour la plupart des bricoleurs, cette solution est assez onéreuse.

*GOOGLE*, *Intel* et *CISCO* sont engagées dans l'Internet des Objets. Par contre, la encore, ces solutions sont moins adaptés pour les personnes qui veulent connecter leurs objets pour un faible coût d'installation.

## Technologies utilisées

- Raspberry Pi
- Python
- SQLAlchemy ORM
- FLASK Web Framework
- GSM

<img src="https://github.com/Eih3/LYSA_Solution/blob/master/img/technos.png" width="700" />

Cette solution est installée sur un *Raspberry Pi 3*. L'utilisation d'un système d'exploitation *Linux* permet de garantir rapidité et sécurité, ce qui n'est pas négligeable. En effet, **LYSA** fonctionne à l'aide de scripts *Python* et d'un modem *GSM*, la rapidité d'execution et de traitement est donc primordiale.

## Fonctionnements

La solution **LYSA** fonctionne sur le principe de *Serveur / Clients*. 

### Client

Dans l'exemple ci-dessous, le microcontrôleur est un *Arduino*. Le rôle du *client* est en fait de récolter les données des capteurs, de traiter ces informations et de les envoyées au *serveur* par le biais du module *GSM*. Il est de même possible de contrôler des actionneurs par les ordres reçus du module *GSM*, eux même provenant de l'interface *Web* du *serveur*.

<img src="https://github.com/Eih3/LYSA_Solution/blob/master/img/client.png" width="700" />

### Serveur

<!-- Le *Raspberry Pi 3* héberge le -->

<img src="https://github.com/Eih3/LYSA_Solution/blob/master/img/server.png" width="700" />

