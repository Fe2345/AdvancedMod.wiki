tModLoader提供了很多接口用于进行模组联动。通过这些接口，你可以完成很多有趣的事

下文展示了和Advanced Mod使用Call()进行联动的方法

## Call接口列表

|字段                |类型                 |返回值              |返回值类型           |备注                 |
|--------------------|--------------------|--------------------|--------------------|--------------------|
|MutationMode        |string              |世界是否处于异变模式  |bool                |对于虚空模式的判断，只需此项和Main.masterMode均为true|
|downedTreeDiagrammer|string              |树状图设计者Boss是否已被击败|bool          |                    |

