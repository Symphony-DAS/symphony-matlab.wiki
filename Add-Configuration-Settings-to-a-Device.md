You can attach arbitrary key/value pairs, called configuration settings, to a `Device`. Configuration settings can be used to document the state of a `Device` during an experiment, such as its gain, mode, NDFs, etc. These settings may either be added on-the-fly in the **Devices** window after initializing a rig, or explicitly defined in a `RigDescription`. The current configuration settings are saved with each `Epoch`.

This example shows how to add configuration settings to a `Device` within a `RigDescription`.

- [Step 1: Open or create a rig description](#step-1-open-or-create-a-rig-description)
- [Step 2: Add configuration settings](#step-2-add-configuration-settings)
- [Step 3: Constrain setting values](#step-3-constain-setting-values)

### Step 1: Open or create a rig description
Open or recreate the ["Demo"](Write-a-Rig-Description) `RigDescription` so you have something to work with.

```matlab
classdef Demo < symphonyui.core.descriptions.RigDescription

    methods

        function obj = Demo()
            import symphonyui.builtin.daqs.*;
            import symphonyui.builtin.devices.*;

            daq = HekaSimulationDaqController();
            obj.daqController = daq;

            % Add a MultiClamp device with name = Amp, channel = 1
            amp = MultiClampDevice('Amp', 1).bindStream(daq.getStream('ANALOG_OUT.0')).bindStream(daq.getStream('ANALOG_IN.0'));
            obj.addDevice(amp);

            % Add a LED device with name = Green LED, units = volts
            green = UnitConvertingDevice('Green LED', 'V').bindStream(daq.getStream('ANALOG_OUT.1'));
            obj.addDevice(green);
        end

    end

end
```

### Step 2: Add configuration settings
Add a configuration setting named "ndfs" with an initial value of "0.3" to the "Green LED" `Device` by adding a line calling the `addConfigurationSetting()` method.

```matlab
green.addConfigurationSetting('ndfs', '0.3');
```

Add configuration setting named "gain" with an initial value of "high" to the "Green LED" `Device` by adding another line calling the `addConfigurationSetting()` method.

```matlab
green.addConfigurationSetting('ndfs', '0.3');
green.addConfigurationSetting('gain', 'high');
```

The "Green LED" `Device` now has two configuration settings.

```matlab
classdef Demo < symphonyui.core.descriptions.RigDescription

    methods

        function obj = Demo()
            import symphonyui.builtin.daqs.*;
            import symphonyui.builtin.devices.*;

            daq = HekaSimulationDaqController();
            obj.daqController = daq;

            % Add a MultiClamp device with name = Amp, channel = 1
            amp = MultiClampDevice('Amp', 1).bindStream(daq.getStream('ANALOG_OUT.0')).bindStream(daq.getStream('ANALOG_IN.0'));
            obj.addDevice(amp);

            % Add a LED device with name = Green LED, units = volts
            green = UnitConvertingDevice('Green LED', 'V').bindStream(daq.getStream('ANALOG_OUT.1'));
            green.addConfigurationSetting('ndfs', '0.3');
            green.addConfigurationSetting('gain', 'high');
            obj.addDevice(green);
        end

    end

end
```

Initialize the "Demo" `RigDescription` in Symphony and select **Configure > Devices** to view and edit these settings.

![edit settings](images/add-configuration-settings-to-a-device/edit-settings.png)

### Step 3: Constrain setting values
Configuration settings use the same [`PropertyDescriptor`](Property-Descriptors) system used throughout Symphony. Therefore you have the capability to constrain setting values based on a `PropertyType` you specify when adding the setting.

Edit the line where you add the "ndfs" configuration setting to specify a `PropertyType` that constrains the value to a set of possible values.

```matlab
green.addConfigurationSetting('ndfs', {'0.3'}, ...
    'type', symphonyui.core.PropertyType('cellstr', 'row', {'0.3', '0.6', '1.2', '3.0', '4.0'}));
```

<table cellspacing="0" class="note" summary="Note" cellpadding="5" border="1"><tbody><tr width="90%"><td>
<b>Note:</b> You must stick brackets around '0.3' because you are specifying a "cellstr" <code>PropertyType</code> and the initial value must now be a cellstr.
</td></tr></tbody></table>

Edit the line where you add the "gain" configuration setting to specify a `PropertyType` that constrains the value to a selection of possible values.

```matlab
green.addConfigurationSetting('gain', 'high', ...
    'type', PropertyType('char', 'row', {'low', 'medium', 'high'}));
```

Now if you reinitialize the "Demo" `RigDescription` in Symphony and select **Configure > Devices** you will see that the configuration setting values are constrained based on the `PropertyTypes` you specified.

 ![constrained1](images/add-configuration-settings-to-a-device/constrained1.png)

 ![constrained2](images/add-configuration-settings-to-a-device/constrained2.png)
