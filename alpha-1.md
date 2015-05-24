## nedomi Aplha 1

*This is our development diary where we keep track of what is going on and what is about to happen. Unfortunatelly it is in Bulgarian. We will try to contain it to this place and will continue to use it just as long as we are still only bulgarians commiting in the repo. Granted, not many will decide to contribute to project which has so much illegible stuff in it.*

За да можем да пуснем първата алфа ще ни трбват няколко неща. Най - общо казано това са следните:

* Създаване на модули за [логика на request-a](modules-core), [изходни филтри](modules-output), [входящи филтри](modules-input), [ъпстрийм](modules-upstream), [лог](modules-log). Ще трябва да помислим и за тяхната [конфигурация](modules-configuration).
* [Зареждане на кеша от диска](cache-loading)
* [Разбиране на HTTP хедърите за кеширане](HTTP-caching-spec)
* [mpeg4 и flv модули за ?start=](progressive-download)
* [Google's context lib](contexts)

Докато правим всички тези неща ще трябва да проверяваме и [производителноста](performance) на сървъра.