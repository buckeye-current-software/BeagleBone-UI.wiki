# API reference

## Single variable

### URI
`/api/message/<messageName>`

### Parameters
`<messageName>`
CAN message name (string)

### Response
JSON:
`{ messageName: <messageName>,
   messageValue: <messageValue>,
   status: <messageStatus>,
   unit: <messageUnit> }`

Variable       |  Meaning 
---------------|------------
messageName    | The message name passed in the request
messageValue   | The numeric value of the message
messageStatus  | The status of the message, one of: "OK", "Warn", "Fail", "NoData"
messageUnit    | The unit of the message (SI abbreviation), e.g., "kW" or "mV"

## Multi-variable (system)
The `/api/system/` method allows for a predefined set of variables to be queried all at once.

### URI
`/api/system/<systemName>`

### Parameters
`<systemName>`
CAN system name (string): one of "powertrain", "charging", "heartbeats"

### Response
JSON: a list of messages as above
`{
   { messageName: <message1Name>
     messageValue: <message1Value>,
     status: <message1Status>,
     unit: <message1Unit> },
   { messageName: <message2Name>
     messageValue: <message2Value>,
     status: <message2Status>,
     unit: <message2Unit> },
... }`

where the messages are the following: 

systemName       | Variables
-----------------|------------------
"powertrain"     | PhaseAtemp, BusVoltage, MotorId, MotorTemp, MotorVelocity, PackTemp, PackSOC, PackBalance, PrechargeCont, MainCont, EStop
"charging"       | (to be determined)
"heartbeats"     | (to be determined)

## Bike status

### URI
`/api/vehicleStatus`

### Response
JSON:
`{ highVoltage: <HVStatus>,
   EStop: <EStopStatus>,
   FrameFault: <FrameFaultStatus> }`

Variable       |  Meaning 
---------------|------------
highVoltage    | The vehicle HV status (main_cont \|\| precharge_cont), "True" or "False"
EStop          | The state of the emergency stop button, "True" or "False" ("True" means the emergency stop is activated / open)
FrameFault     | The vehicle frame fault status, "True" or "False"