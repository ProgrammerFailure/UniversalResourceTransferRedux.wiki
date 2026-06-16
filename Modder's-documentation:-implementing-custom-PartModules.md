# Implementing custom `PartModule`s

Any `PartModule` one would wish to implement using URT Redux must do the following things:

* Implement `IURT_Transmitter` or `IURT_Receiver` as appropriate. This involves a `GetTransmitterInfo()`/`GetReceiverInfo()` function with a complicated output; see the documentation for the [built in modules](https://github.com/ProgrammerFailure/UniversalResourceTransferRedux/wiki/Modder's-documentation:-built-in-PartModules) for further explanation of what each one does.

* Wait for `URT_Registry.Instance` to be set to an instance of `URT_Registry` before proceeding with initialization. This can be achieved as follows:

```csharp
private URT_Registry registry;

public void Start()
{
    if (!HighLogic.LoadedSceneIsFlight) return;
    StartCoroutine(WaitForRegistry());
}

// Core loop stuff
private IEnumerator WaitForRegistry()
{
    while (URT_Registry.Instance == null)
    {
        yield return null;
    }

    registry = URT_Registry.Instance;
    InitTransmitter();
}
```

* Check if it has a preexisting `transmitterId` or `receiverId` (or whatever field you are using to track the ID), and, if it is not yet initialized, register itself. An example:

```csharp
private void InitTransmitter()
{
    if (!HighLogic.LoadedSceneIsFlight)
    {
        return;
    }

    if (transmitterID == -1)
    {
        try
        {
            transmitterID = registry.RegisterNewTransmitter(
                this.part.flightID,
                this,
                GetTransmitterInfo(),
                transmitterModuleId
            );
        }
        catch (InvalidOperationException ex)
        {
            Debug.LogError($"[URT]: Could not register transmitter! Exception: {ex}");
            isTransmitting = false;
            this.moduleIsEnabled = false;
            return;
        }
    }
}
```

* Register the `PartModule` as an active transmitter/receiver module for caching purposes:

```csharp
registry.RegisterActiveTransmitter(transmitterID, this);
```

* Register various callbacks:

```csharp
Fields["isTransmitting"].uiControlFlight.onFieldChanged = OnTransmissionStateChanged;
Fields["maxTransmittedPowerGUI"].uiControlFlight.onFieldChanged = OnTransmissionStateChanged;

Fields["isReservedForActive"].uiControlFlight.onFieldChanged =
    new Callback<BaseField, object>((field, obj) =>
    {
        if (isReservedForActive)
        {
            registry.DeregisterManualTransmitter(transmitterID);
            registry.RegisterReservedForActiveVesselTransmitter(transmitterID);
        }
        else
        {
            registry.DeregisterReservedForActiveVesselTransmitter(transmitterID);
        }
    });

Fields["isManuallyTargeting"].uiControlFlight.onFieldChanged =
    OnManualTransmissionStateChanged;
```

* Register its current state:

```csharp
private void OnTransmissionStateChanged(BaseField field, object obj)
{
    if (!isTransmitting)
    {
        registry.OnTransmitterMaxPowerChanged(transmitterID, 0);
        return;
    }

    registry.OnTransmitterMaxPowerChanged(
        transmitterID,
        maxTransmittedPowerGUI * inputResourceEnergyFactor
    );
}
```

* Fetch its actual transmitted or received amount from the registry in `FixedUpdate()` and carry out its business logic:

```csharp
currentTransmittedAmount =
    registry.transmitterTransmittedAmounts[transmitterID];
```