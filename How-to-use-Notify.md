**Server**
`TriggerClientEvent('bixbi_core:Notify', source, '', 'test message', 5000)`

***

**Client**

`exports['bixbi_core']:Notify('', 'test message', 5000)`

`TriggerEvent('bixbi_core:Notify', '', 'test message', 5000)`

***

**Format**

_**(type, message, time)**_

Type = 'error', 'success', '' or nil (info)

Message = What you want it to say

Time = How long to appear. Default = 5000

