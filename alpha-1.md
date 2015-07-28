*This is our development diary where we keep track of what is going on and what is about to happen. Unfortunatelly it is in Bulgarian. We will try to contain it to this place and will continue to use it just as long as we are still only bulgarians commiting in the repo. Granted, not many will decide to contribute to project which has so much illegible stuff in it.*

За да можем да пуснем първата алфа ще ни трбват няколко неща. Най - общо казано това са следните:

* Създаване на модули за [логика на request-a](modules-core), [изходни филтри](modules-output), [входящи филтри](modules-input), [ъпстрийм](modules-upstream), [лог](modules-log). Ще трябва да помислим и за тяхната [конфигурация](modules-configuration).
* [Зареждане на кеша от диска](cache-loading)
* [Разбиране на HTTP хедърите за кеширане](HTTP-caching-spec)
* [mpeg4 и flv модули за ?start=](progressive-download)
* [Google's context lib](contexts)

Докато правим всички тези неща ще трябва да проверяваме и [производителноста](performance) на сървъра.

### Естествен ред на разработката

Струва ми се, че с цел да не се преправя скоро написан код, ще е хубаво да определим реда в който да се направят оставащите неща в nedomi. Тук изброявам тикетите по важност, до колкото мога аз да я преценя. Това, горе долу, трябва да е и реда, в който ще ги пишем. По - горните са по - важни.

* [#13 Google context lib](../issues/13)
* [#9 Cache loading after restart](../issues/9)
* [#26 Modules Configuration](../issues/26)
* [#6 Input filters modules](../issues/6) - ако някой измисли име по - хубаво от "input filter" е добре дошъл да го предложи.
* [#11 Abide by the HTTP caching spec](../issues/11)
* [#12 Cache expiration mechanism](../issues/12)
* [#5 Output filter modules](../issues/5)
* [#16 MPEG4 container output module](../issues/16)
* [#15 FLV containre output module](../issues/15)

Естествено, бъговете е хубаво да се оправят преди по - нататъчни фийчъри. С оглед на това ще ги сложа в отделна секция. За щастие за сега си мисля, че не са някакъв "blocker" за другите неща, които вършим.

* [#14 LRU size bug](../issues/14)
* [#1 Mid request origin changes](../issues/1)
* [#27 Server Status page does not show cache statistics](../issues/27)