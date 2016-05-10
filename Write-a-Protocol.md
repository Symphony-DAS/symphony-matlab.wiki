This example shows how to write a `Protocol`.

- [Step 1: Create a class](#step-1-create-a-class)
- [Step 2: Add properties](#step-2-add-properties)
- [Step 3: Override methods](#step-3-override-methods)

### Step 1: Create a class
A `Protocol` is simply a MATLAB class that [subclasses](http://www.mathworks.com/help/matlab/matlab_oop/creating-subclasses--syntax-and-techniques.html) from `symphonyui.core.Protocol`.

Create a new class in your personal Symphony [package](Create-a-Package) by navigating to the package in MATLAB's **Current Folder**, right-clicking on the "+protocols" directory, and selecting **New File > Class**.

![new class](images/write-a-protocol/new-class.png)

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

Remove the comments and edit the classdef line to subclass from the `symphonyui.core.Protocol` class.

```matlab
classdef Demo < symphonyui.core.Protocol

    properties
    end

    methods
    end

end
```

You now have an empty `Protocol`.

### Step 2: Add properties
The [properties](http://www.mathworks.com/help/matlab/matlab_oop/specifying-properties.html) of a `Protocol` define the user-configurable values that populate the **Protocol Properties** section of the main window when your `Protocol` is selected.

Add a few properties to the "Demo" properties block to accept user-configurable values for a pulse.

```matlab
classdef Demo < symphonyui.core.Protocol

    properties
        amp
        preTime
        stimTime
        tailTime
        pulseAmplitude
        numberOfAverages
    end

    methods
    end

end
```

Add a [default value](http://www.mathworks.com/help/matlab/matlab_oop/specifying-properties.html#brqy3km-10) and comment to each property to make the `Protocol` more user-friendly.

```matlab
classdef Demo < symphonyui.core.Protocol

    properties
        amp = 'Amp'                     % Output amplifier
        preTime = 50                    % Pulse leading duration (ms)
        stimTime = 500                  % Pulse duration (ms)
        tailTime = 50                   % Pulse trailing duration (ms)
        pulseAmplitude = 100            % Pulse amplitude (mV or pA)
        numberOfAverages = 5            % Number of epochs
    end

    methods
    end

end
```

You now have a `Protocol` with user-configurable properties.

![properties](images/write-a-protocol/properties.png)

<table cellspacing="0" class="note" summary="Note" cellpadding="5" border="1"><tbody><tr width="90%"><td>
<b>Note:</b> All <code>Protocols</code> inherit a "sampleRate" property.
</td></tr></tbody></table>

### Step 3: Override methods
The behavior of a `Protocol` is defined by [overriding methods](http://www.mathworks.com/help/matlab/matlab_oop/modifying-superclass-methods-and-properties.html) of the `symphonyui.core.Protocol` superclass. The methods include (not a complete list):

- `prepareRun(obj)` - Override to do setup before any epochs have been run.
- `prepareEpoch(obj, epoch)` - Override to add stimuli and responses to each new epoch.
- `completeEpoch(obj, epoch)` - Override to perform post-epoch clean up, analysis, etc.
- `shouldContinuePreparingEpochs(obj)` - Override to indicate if more epochs should be prepared.
- `shouldContinueRun(obj)` - Override to indicate if the `Protocol` should continue running.
- `completeRun(obj)` - Override to perform any clean up, post-analysis, etc. after all epochs have been run.

Override the `prepareEpoch(obj, epoch)` method in the "Demo" `Protocol` so you can add a stimulus and response to each epoch.

```matlab
classdef Demo < symphonyui.core.Protocol

    properties
        amp = 'Amp'                     % Output amplifier
        preTime = 50                    % Pulse leading duration (ms)
        stimTime = 500                  % Pulse duration (ms)
        tailTime = 50                   % Pulse trailing duration (ms)
        pulseAmplitude = 100            % Pulse amplitude (mV or pA)
        numberOfAverages = 5            % Number of epochs
    end

    methods

        function prepareEpoch(obj, epoch)

        end

    end

end
```
