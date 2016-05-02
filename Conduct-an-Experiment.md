You conduct an experiment with Symphony by running a series of `Protocols` and recording the results to file. Each file you create encompasses an entire experiment from start to finish, meaning that at the end of a session with Symphony you are generally left with a single file containing all of your data.

This example shows how to create a file, add sources and epoch groups, and record data.

- [Step 1: Create a file](#step-1-create-a-file)
- [Step 2: Add a source hierarchy](#step-2-add-a-source-hierarchy)
- [Step 3: Begin an epoch group](#step-3-begin-an-epoch-group)
- [Step 4: Record data](#step-4-record-data)

### Step 1: Create a file
Create a new file by selecting **File > New...** on the Symphony main window.

You will be prompted to input a name and location for the file as well as select an `ExperimentDescription`. An `ExperimentDescription` describes metadata you want to attach to the `Experiment` entity of the file. Descriptions are covered in more detail later. For now, leave it as "Electrophysiology" and press **OK**.

![new file](images/experiment/new file.png)

The **Data Manager** window will appear showing the contents of your file.

![data manager](images/experiment/data manager.png)

The data manager window includes two panes:
- **Entity Tree** - Select entities in the file.
- **Entity Details** - Edit the currently selected entity.

The file contains an `Experiment`, which is the root of the **Entity Tree**. You can enter the `Experiment` details now in the **Entity Details** pane or come back to it at any time during the experiment.

![experiment details](images/experiment/experiment details.png)

### Step 2: Add a source hierarchy
One of the first tasks before recording data is to add at least one `Source` to your `Experiment`. `Sources` represent the subject of an experiment.

Add a `Source` by selecting the **Add Source** button at the top of the **Data Manager** window. You will be prompted to select a parent and a `SourceDescription`. Like an `ExperimentDescription`, a `SourceDescription` describes metadata you want to attach to the `Source` entity. Descriptions are covered in more detail later. For now, select a "Subject" description and press **Add**.

![add source](images/experiment/add source.png)

The `Experiment` now contains a `Source` called "Subject". Again, you can enter the `Source` details now or come back to it at any time during the experiment.

![source details](images/experiment/source details.png)

`Sources` may be nested to describe tissues, cells, regions, etc. contained in another `Source`. Add a nested `Source` by selecting the **Add Source** button again. Make sure the "Subject" `Source` is selected as the parent and press **Add**.

![add nested source](images/experiment/add nested source.png)

The "Subject" `Source` now contains a nested `Source` called "Preparation".

![nested source details](images/experiment/nested source details.png)

### Step 3: Begin an epoch group

### Step 4: Record data
