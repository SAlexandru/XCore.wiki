###What does XCore do?

No, it does not write software analyses for you! This is something you will have to continue doing even if you use XCore. However, it will help you organize your tool.

The following figure shows a generic architecture for a software analysis tool. In essence, it has a front-end for user interaction purposes and a back-end used to extract facts (e.g., a source code parser) that are going to be used during analyzed.

<img src="https://github.com/SAlexandru/XCore/blob/master/Docs/Tutorial/WhyXCore.png" align="middle" width="400">

The facts captured by the tool represent a model of the investigated application. At the source code level (in the tool) this model is described in the form of a meta-model. Next, the data from the model is investigated by the analyzes implemented in the tool.


