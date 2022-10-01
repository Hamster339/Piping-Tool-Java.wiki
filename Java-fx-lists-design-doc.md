## Introduction
This document will outline and explain the approach to adding the lists to the UI screen.

## screen layout
Each list is represented with a JavaFX vBox added to the scene.

The structure of the box is as follows:

```
<list box>  
    <Tile vBox>  
        <Title Text> list title <\titletext>  
    </Tile vBox>  
     
    <Tune vBox>  
        <Tune Text> name of tune <\tune text>  
    </Tune vBox>  
   .... (another vBox for each tune added)  
  
</list box>
```

* Each tune has been placed in a new vBox to add padding around each tune name as you cant add padding to text nodes in JavaFX


## CSS
The style of the whole screen is defined in an external CSS file called appStyle.css

as each node is created the style sheet is applied to it with an id, that is used in the CSS file to change the properties.

## FXML
It is possible to define the layout of the lists in an FXML file. It was decided not to use this, as in this program the number of lists and the number of tunes in each list is dynamic and it was difficult to represent this in the FXML file.

Instead the nodes will be specified and added in the java code.
