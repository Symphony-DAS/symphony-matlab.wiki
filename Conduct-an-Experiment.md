You conduct an experiment with Symphony by running a series of `Protocols` and recording the results to file. Each file you create encompasses an entire experiment from start to finish, meaning that at the end of a session with Symphony you are generally left with a single file containing all of your data.

This example shows how to create a file, add sources and epoch groups, and record epochs.

- [Step 1: Create a file](#step-1-create-a-file)
- [Step 2: Add a source hierarchy](#step-2-add-a-source-hierarchy)
- [Step 3: Begin an epoch group](#step-3-begin-an-epoch-group)
- [Step 4: Record epochs](#step-4-record-epochs)

### Step 1: Create a file
Create a new file by selecting **File > New...** on the Symphony main window.

You will be prompted to input a name and location for the file as well as select an `ExperimentDescription`. An `ExperimentDescription` describes metadata you want to attach to the `Experiment` entity of the file. You can make your own `ExperimentDescriptions` but for now leave it as "Electrophysiology" and press **OK**.

![new file](images/conduct-an-experiment/new-file.png)

The **Data Manager** window will appear showing the contents of your file.

![data manager](images/conduct-an-experiment/data-manager.png)

The data manager window includes two panes:
- **Entity Tree** - Select entities in the file.
- **Entity Details** - Edit the currently selected entities.

At the root of the **Entity Tree** is the `Experiment` entity. Every file contains one, and only one, `Experiment`. You can enter the `Experiment` details now in the **Entity Details** pane or come back to it at any time during the experiment.

![experiment details](images/conduct-an-experiment/experiment-details.png)

### Step 2: Add a source hierarchy
Before beginning an `EpochGroup` you must add at least one `Source` to your `Experiment`. `Sources` represent the subject of an experiment.

Add a `Source` by selecting the **Add Source** button at the top of the **Data Manager** window. You will be prompted to select a parent and a `SourceDescription`. Like an `ExperimentDescription`, a `SourceDescription` describes metadata you want to attach to the `Source` entity. You can make your own `SourceDescriptions` but for now select a "Subject" description and press **Add**.

![add source](images/conduct-an-experiment/add-source.png)

The `Experiment` now contains a `Source` called "Subject". You can enter the `Source` details now or come back to it at any time during the experiment.

![source details](images/conduct-an-experiment/source-details.png)

`Sources` may be nested to describe tissues, cells, regions, etc. contained in another `Source`. Add a nested `Source` by selecting the **Add Source** button again. Make sure the "Subject" `Source` is selected as the parent and press **Add**.

![add nested source](images/conduct-an-experiment/add-nested-source.png)

The "Subject" source now contains a nested `Source` called "Preparation".

![nested source details](images/conduct-an-experiment/nested-source-details.png)

### Step 3: Begin an epoch group
Now that you have at least one `Source` in your `Experiment`, you can begin an `EpochGroup`. `EpochGroups` represent logical groups of `Epochs` within an experiment. `Epochs` are the fundamental unit of data in Symphony.

Begin an `EpochGroup` by selecting the **Begin Epoch Group** button at the top of the **Data Manager** window. You will be prompted to select a parent, a `Source`, and a `EpochGroupDescription`.  You can make your own `EpochGroupDescriptions` but for now select the "Control" description, "Preparation" source, and press **Begin**.

![begin epoch group](images/conduct-an-experiment/begin-epoch-group.png)

The `Experiment` now contains an open `EpochGroup` called "Control". This is the current `EpochGroup` in the experiment, as indicated by the red dot in the lower right-hand corner of its icon. Data is always recorded to the current `EpochGroup`.

![epoch group details](images/conduct-an-experiment/epoch-group-details.png)

### Step 4: Record epochs
Now that you have a current `EpochGroup`, you can begin recording `Epochs`. If you look back at the main Symphony window you will notice that the **Record** button is now enabled.

![record button](images/conduct-an-experiment/record-button.png)

Select the "Led pulse" protocol in the main Symphony window and press **Record**. When the `Protocol` completes, you will notice that a new `EpochBlock` entity called "Led pulse" exists under your `EpochGroup`, and a series of `Epochs` exist under that `EpochBlock`.

![epoch block](images/conduct-an-experiment/epoch-block.png)

You can select any of these new entities to view their details.

![epoch details](images/conduct-an-experiment/epoch-details.png)

Select the "Pulse" protocol in the main Symphony window and press **Record** again. When the `Protocol` completes, another `EpochBlock` called "Pulse" will appear under your `EpochGroup`.

![epoch block2](images/conduct-an-experiment/epoch-block2.png)

As you continue with your experiment, the "Sources" and "Epoch Groups" list will grow. You may, for instance, prepare another preparation or introduce another subject, in which case you will want to add more `Source` entities. You may also end and begin new `EpochGroups` to delineate changes in experimental conditions.

![experiment](images/conduct-an-experiment/complete-experiment.png)

When you are finished with the experiment, close the **Data Manager** window and confirm you want to close the file.

A file containing your data will now exist at the location you specified in Step 1.

![data file](images/conduct-an-experiment/data-file.png)
