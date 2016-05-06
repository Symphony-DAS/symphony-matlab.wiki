A `RigDescription` describes the devices in an electrophysiology setup. In a typical setup, each amplifier channel, stimulation device (LED, valve, etc.) and monitoring device (temperature controller, light meter, etc.) is represented by a distinct device in a `RigDescription`.

This example shows how to create a `RigDescription`.

- [Step 1: Create a class](#step-1-create-a-class)
- [Step 2: Set the DAQ controller](#step-2-set-the-daq-controller)
- [Step 3: Add devices](#step-3-add-devices)
- [Step 4: Bind devices](#step-4-bind-devices)

### Step 1: Create a class
Navigate to your personal Symphony [package](Create-a-Package) in MATLAB's **Current Folder** pane. Right-click on the "+rigs" directory, and select **New File > Class**.

![new class](images/write-a-rig-description/new-class.png)

Name the class file "Demo.m" and open it in the MATLAB Editor.

```matlab
classdef Demo
    %DEMO Summary of this class goes here
    %   Detailed explanation goes here

    properties
    end

    methods
    end

end
```

Remove the comments and properties block and edit the classdef line to [subclass](http://www.mathworks.com/help/matlab/matlab_oop/creating-subclasses--syntax-and-techniques.html) from the `symphonyui.core.descriptions.RigDescription` class.

```matlab
classdef Demo < symphonyui.core.descriptions.RigDescription

    methods
    end

end
```

Add a [constructor method](http://www.mathworks.com/help/matlab/matlab_oop/class-constructor-methods.html) with no input arguments.

```matlab
classdef Demo < symphonyui.core.descriptions.RigDescription

    methods

        function obj = Demo()

        end

    end

end
```

You now have an empty `RigDescription`.

### Step 2: Set the DAQ controller
A `DaqController` manages an A/D device such as an ITC-18. Symphony comes with two built-in `DaqController` implementations:

- `symphonyui.builtin.daqs.HekaDaqController` - Manages a Heka/Instrutech DAQ interface (ITC-16, ITC-18, or ITC-1600).
- `symphonyui.builtin.daqs.HekaSimulationDaqController` - Manages a simulated Heka/Instrutech DAQ interface (requires no attached hardware).

Set the "Demo" `DaqController` by instantiating a `HekaSimulationDaqController` in the constructor method and assigning it to the `daqController` property of the description.

```matlab
function obj = Demo()
    import symphonyui.builtin.daqs.*;

    daq = HekaSimulationDaqController();
    obj.daqController = daq;
end
```

<table cellspacing="0" class="note" summary="Note" cellpadding="5" border="1"><tbody><tr width="90%"><td>
<b>Note:</b> The <a href="http://www.mathworks.com/help/matlab/ref/import.html">import</a> statement simply allows you to refer to a class without specifying the entire package name.
</td></tr></tbody></table>

You now have a `RigDescription` that describes a rig with a simulated Heka DAQ interface.

### Step 3: Add devices
A `Device` represents a single physical hardware device attached to a rig. Symphony comes with four built-in `Device` implementations:

- `symphonyui.builtin.devices.AxopatchDevice` - Represents an Axopatch device.
- `symphonyui.builtin.devices.MultiClampDevice` - Represents a MultiClamp 700[A,B] device.
- `symphonyui.builtin.devices.UnitConvertingDevice` - Represents a generic device (LED, valve, temperature controller, etc.).
- `symphonyui.builtin.devices.CalibratedDevice` - Represents a `UnitConvertingDevice` with an associated lookup table (LUT).

Add a `MultiClampDevice` named "Amp" to the "Demo" `RigDescription` by instantiating an instance and passing it as a parameter to the `addDevice()` method.

```matlab
function obj = Demo()
    import symphonyui.builtin.daqs.*;
    import symphonyui.builtin.devices.*;

    daq = HekaSimulationDaqController();
    obj.daqController = daq;

    % Add a MultiClamp device with name = Amp, channel = 1
    amp = MultiClampDevice('Amp', 1);
    obj.addDevice(amp);
end
```

Now add a `UnitConvertingDevice` named "Green LED".

```matlab
function obj = Demo()
    import symphonyui.builtin.daqs.*;
    import symphonyui.builtin.devices.*;

    daq = HekaSimulationDaqController();
    obj.daqController = daq;

    % Add a MultiClamp device with name = Amp, channel = 1
    amp = MultiClampDevice('Amp1', 1);
    obj.addDevice(amp);

    % Add a LED device with name = Green LED, units = volts
    green = UnitConvertingDevice('Green LED', 'V');
    obj.addDevice(green);
end
```

You now have a `RigDescription` with a simulated Heka DAQ interface and two devices.

### Step 4: Bind devices
