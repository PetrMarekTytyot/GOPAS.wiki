Návrhové vzory v prostředí .NET (Design & Patterns)
GOPAS GOC274 29.8.2022 - 2.9.2022   učebna B931, heslo Pa$$w0rd
školitel Miroslav Bradič
metrem na Karlovo náměstí (východ Karlovo náměstí), tramvaj 22 na KOOH-I-NOOR - nebo o zastávku dřív -Čechovo Náměstí 
[Zdrojáky vúukových projektů](https://github.com/PetrMarekTytyot/GOPAS/tree/main/GOC274)

2. 9. 2022
strategy state, Visitor
Pecinovský - autor knih o  design & patterns
např. https://www.academia.edu/47762132/M%C3%BDty_ve_v%C3%BDuce_programov%C3%A1n%C3%AD_a_metodika_Design_Patterns_First
pattern forward/reciever

pattern blackboard - 
pattern mikrokernel - 

MEF (manage extensibility framework) - plugin v .NET
základem je inversion of control container CompositionContainer z System.ComponentModel.Composition
	


1. 9. 2022 odjezd z HK 6:35, příjezd do prahy 7:45, metro černý most  7:56, tramvaj 22 8:19 příjezd na čechovo náměstí 8:39 - paráda!
pattern chain of responsibility
template method pattern - definice struktury metody, ne její obsah, ten se definuje až v potomkov
SOA = Mr. Thomas Erl  SOA patterns
prototype
builder
proxy   smart proxy (format in or out), intercepting proxy (podmíněné), remove proxy (vzdálené volání) - pokud je jiný účel, je to decorator
adapter
bridge - oddělit interface od jeho implementace
dekorátor versus proxy
Abstract Syntax tree (AST) 
iterator 
mediator

	
31. 8. 2022 odjezd z HK 6:45 - omylem, příjezd do Prahy okolo 8, 8:10 metro, v učebně 8:56!
https://martinfowler.com/

MVVM
INotifyPropertyChanged

kompenzační logika
command pattern  - typ gateway se specifickým účelem

viewHandler
pattern observer - převrací směr událostí
pattern command


30. 8. 2022 odjezd z HK okolo 6:48 (přes kukleny), příchod do učebny 9:00 (odjezd Metro černý Most 8:07)
pattern facade
zítra bude pattern ViewHandler - 
MetaData interface - (může) prázdný interface pro rozpoznání konkrétního view  , je to i pattern
jinak pojmenované scoups	

MVP
Models Presenters, Views

29. 8. 2022 příchod 9:02
Enterprise OOP
cena za změnu


GOF gang of four
Robert Martin (uncle Bob) guru Design Patterns
Martin Fowler book patterns
GRASP - (object oriented design)
vyšší sada principů SOLID 
Open close princip https://en.wikipedia.org/wiki/Open%E2%80%93closed_principle

MVC - model view contrroler
MV* 
MVC		MVP		MVVM

Singleton - 
lazy<singleton>

FactoryMethod

IoC - inversion of control   - Fowler to nazval DI
IoCC/DIC
Microsoft MEF framework
Microsoft Unity
OpenSource CastleWindsor
	AutoFaq
	NInject / kontejner nazývá kernel  http://www.ninject.org/