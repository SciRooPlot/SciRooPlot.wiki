# Predifined Plot Templates
## Obtaining Predifined Plot Templates
There are four predefined Plot Templates currently implemented. They are called **1d**, **1d_ratio**, **2d** and **1d_3panels**. They are defined in PlotManager.cxx and can be obtained with the function `PlotManager::GetPlotTemplate()`:
```c++
plotManager.AddPlotTemplate(PlotManager::GetPlotTemplate("1d"));
plotManager.AddPlotTemplate(PlotManager::GetPlotTemplate("2d"));
plotManager.AddPlotTemplate(PlotManager::GetPlotTemplate("1d_ratio"));
plotManager.AddPlotTemplate(PlotManager::GetPlotTemplate("1d_3panels"));
```

## Modifying Predifined Plot Templates
You can also modify them like this:
```c++
auto plotTemplate = PlotManager::GetPlotTemplate("1d"); // load the default 1d plot template into a variable
plotTemplate[1]['X'].SetColor(kRed); // Set the default color for the first pad to kRed
plotManager.AddPlotTemplate(plotTemplate); // Add the changed plotTemplate to the plotManager
```

## Default Settings of Predifined Plot Templates
### 1D
```c++
plo Template.SetTransparent();
plotTemplate[0].SetFrameFill(10, 1001);
plotTemplate[0].SetDefaultMarkerColors(goodColors);
plotTemplate[0].SetDefaultLineColors(goodColors);
plotTemplate[0].SetDefaultFillColors(goodColors);
plotTemplate[0].SetDefaultFillStyles({0});
plotTemplate[0].SetDefaultMarkerStyles({kFullCircle});
plotTemplate[0].SetDefaultLineStyles({kSolid});
plotTemplate[0].SetDefaultTextFont(42);
plotTemplate[0].SetDefaultTextSize(defaultTextSize);
plotTemplate[0].SetDefaultMarkerSize(1.);
plotTemplate[0].SetDefaultLineWidth(3.);
plotTemplate[0].SetDefaultDrawingOptionGraph(points);
plotTemplate[0].SetTransparent();
plotTemplate[0].SetMargins(1. - (frameSize + axisMargin), axisMargin, axisMargin, 1. - (frameSize + axisMargin));
plotTemplate[0]['X'].SetTitleSize(axisTitleSize).SetOppositeTicks().SetMaxDigits(3).SetNoExponent();
plotTemplate[0]['Y'].SetTitleSize(axisTitleSize).SetOppositeTicks().SetMaxDigits(3);
plotTemplate[1].SetPosition(0., 0., 1., 1.);
```