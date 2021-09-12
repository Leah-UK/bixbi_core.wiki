**Server**

`TriggerClientEvent('bixbi_core:Loading', source, 10000, 'test loading')`

***

**Client**

`exports['bixbi_core']:Loading(10000, 'test loading')`

`TriggerEvent('bixbi_core:Loading', 10000, 'test loading')`

***

**Format**

_**(time, message)**_

Remember you'll likely want a Citizen.Wait(time) after calling the above so the script waits the specified "loading" time

