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
To get the optimal out of the predifined plot templates one should provide a screen resolution when retrieving them:
```c++
Plot PlotManager::GetPlotTemplate(const string& plotTemplateName, double_t screenResolution)
```
[See this](https://github.com/SciRooPlot/SciRooPlot/blob/master/src/PlotManager.cxx#L938-L953)

### 1d
```c++
plot Template.SetTransparent();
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
// the framesize is optimized to have a squared look
plotTemplate[0].SetMargins(1. - (frameSize + axisMargin), axisMargin, axisMargin, 1. - (frameSize + axisMargin));
plotTemplate[0]['X'].SetTitleSize(axisTitleSize).SetOppositeTicks().SetMaxDigits(3).SetNoExponent();
plotTemplate[0]['Y'].SetTitleSize(axisTitleSize).SetOppositeTicks().SetMaxDigits(3);
plotTemplate[1].SetPosition(0., 0., 1., 1.);
```

### 2d
```c++
plotTemplate.SetDimensions(int32_t(std::round(wideSideScale * pixelBase)), pixelBase, true);
plotTemplate.SetTransparent();
plotTemplate[0].SetFrameFill(10, 1001);
plotTemplate[0].SetDefaultDrawingOptionHist2d(colz);
plotTemplate[0].SetDefaultTextFont(42);
plotTemplate[0].SetDefaultTextSize(defaultTextSize);
plotTemplate[0].SetTransparent();
plotTemplate[0].SetMargins(1. - (frameSize + axisMargin), axisMargin, axisMargin / wideSideScale, 1. - (frameSize + axisMargin) / wideSideScale);
plotTemplate[0]['X'].SetTitleSize(axisTitleSize).SetOppositeTicks().SetMaxDigits(3).SetNoExponent();
plotTemplate[0]['Y'].SetTitleSize(axisTitleSize).SetOppositeTicks().SetMaxDigits(3);
plotTemplate[0]['Z'].SetTitleSize(axisTitleSize).SetMaxDigits(3).SetTitleOffset(1.5);
plotTemplate[0].SetRedrawAxes();
plotTemplate[1].SetPosition(0., 0., 1., 1.);
```

### 1d_ratio
```c++
plotTemplate.SetDimensions(pixelBase, int32_t(std::round(wideSideScale * pixelBase)), true);
plotTemplate.SetTransparent();
plotTemplate[0].SetFrameFill(10, 1001);
plotTemplate[0].SetDefaultMarkerColors(goodColors);
plotTemplate[0].SetDefaultLineColors(goodColors);
plotTemplate[0].SetDefaultFillColors(goodColors);
plotTemplate[0].SetDefaultFillStyles({0});
plotTemplate[0].SetDefaultMarkerStyles({kFullCircle});
plotTemplate[0].SetDefaultLineStyles({kSolid});
plotTemplate[0].SetDefaultMarkerSize(1.);
plotTemplate[0].SetDefaultLineWidth(3.);
plotTemplate[0].SetDefaultDrawingOptionGraph(points);
plotTemplate[0].SetDefaultTextFont(42);
plotTemplate[0].SetTransparent();
double_t ratioFraction = 1. - (1. - axisMargin) / wideSideScale;
plotTemplate[1].SetPosition(0., ratioFraction, 1., 1.);
plotTemplate[2].SetPosition(0., 0., 1., ratioFraction);
plotTemplate[1].SetMargins(1. - frameSize / (1 - axisMargin), 0., axisMargin, 1. - (frameSize + axisMargin));
plotTemplate[2].SetMargins(0., 1. / (wideSideScale * ratioFraction) * axisMargin, axisMargin, 1. - (frameSize + axisMargin));
plotTemplate[1].SetDefaultTextSize(1. / (wideSideScale * (1. - ratioFraction)) * defaultTextSize);
plotTemplate[2].SetDefaultTextSize(1. / (wideSideScale * ratioFraction) * defaultTextSize);
plotTemplate[1]['X'].SetTitleSize(0.).SetLabelSize(0.).SetOppositeTicks().SetNoExponent();
plotTemplate[1]['Y'].SetTitleSize(1. / (wideSideScale * (1 - ratioFraction)) * axisTitleSize).SetOppositeTicks().SetMaxDigits(3);
plotTemplate[2]['X'].SetTitleSize(1. / (wideSideScale * ratioFraction) * axisTitleSize).SetOppositeTicks().SetMaxDigits(3).SetNoExponent();
plotTemplate[2]['Y'].SetTitleSize(1. / (wideSideScale * ratioFraction) * axisTitleSize).SetOppositeTicks().SetMaxDigits(3);
plotTemplate[2]['Y'].SetTitleOffset(0.6); // FIXME: for some reason the ROOT automatic title offset determination does not work for the lower plot
plotTemplate[2].SetRefFunc("1");
plotTemplate[2]['X'].SetTickLength(0.06);
plotTemplate[2]['Y'].SetNumDivisions(305).SetTitleCenter();
```

### 1d_3panels
```c++
// extension of the 1d template with adjacing panels
// first calculate some quantities for the size conversions
double_t totalPixelHeight = pixelBase;
double_t leftMarginPixel = std::round(axisMargin * totalPixelHeight);
double_t rightMarginPixel = std::round((1 - (frameSize + axisMargin)) * totalPixelHeight);
double_t widthFramePixel = totalPixelHeight - leftMarginPixel - rightMarginPixel;
double_t totalPixelWidth = 3 * widthFramePixel + leftMarginPixel + rightMarginPixel;
// margins
double_t leftMarginPad1 = leftMarginPixel / (leftMarginPixel + widthFramePixel);
double_t rightMarginPad3 = rightMarginPixel / (rightMarginPixel + widthFramePixel);
// positions
double_t x1 = (widthFramePixel + leftMarginPixel) / totalPixelWidth;
double_t x2 = x1 + widthFramePixel / totalPixelWidth;
// text scaling factors (for the second and third pad the text will be calculated wrt. the widht instead of the hight (since it is smaller) and therefore need additional scaling
double_t textScalePad2 = totalPixelHeight / widthFramePixel;
double_t textScalePad3 = totalPixelHeight / (widthFramePixel + rightMarginPixel);
// tick length is specified relative to pad width -> since width is different for the three pads, need adjustments to have consistent lengths between the pads
// gauge it to the first pad -> scale by relative width decrease of pad 2 and 3 wrt pad 1
double_t tickLengthPad1 = 0.03;
double_t totalPixelWidthPad1 = widthFramePixel + leftMarginPixel;
double_t tickLengthPad2 = tickLengthPad1 * widthFramePixel / totalPixelWidthPad1;
double_t tickLengthPad3 = tickLengthPad1 * (widthFramePixel + rightMarginPixel) / totalPixelWidthPad1;

plotTemplate.SetDimensions(totalPixelWidth, totalPixelHeight, true);
plotTemplate.SetTransparent();
plotTemplate[0].SetFrameFill(10, 1001);
plotTemplate[0].SetDefaultFillStyles({0});
plotTemplate[0].SetDefaultMarkerStyles({kFullCircle});
plotTemplate[0].SetDefaultLineStyles({kSolid});
plotTemplate[0].SetDefaultTextFont(42);
plotTemplate[0].SetDefaultTextSize(defaultTextSize);
plotTemplate[0].SetDefaultMarkerSize(1.);
plotTemplate[0].SetDefaultLineWidth(1); // adjusted to make it look the same in lower pdf resolution
plotTemplate[0].SetDefaultDrawingOptionGraph(points);
plotTemplate[0].SetTransparent();
plotTemplate[1].SetPosition(0., 0., x1, 1.);
plotTemplate[2].SetPosition(x1, 0., x2, 1.);
plotTemplate[3].SetPosition(x2, 0., 1., 1.);
plotTemplate[1].SetMargins(1. - (frameSize + axisMargin), axisMargin, leftMarginPad1, 0.0);
plotTemplate[2].SetMargins(1. - (frameSize + axisMargin), axisMargin, 0.0, 0.0);
plotTemplate[3].SetMargins(1. - (frameSize + axisMargin), axisMargin, 0.0, rightMarginPad3);
plotTemplate[0]['X'].SetTitleSize(axisTitleSize).SetOppositeTicks().SetMaxDigits(3).SetNoExponent();
plotTemplate[0]['Y'].SetTitleSize(axisTitleSize).SetOppositeTicks().SetMaxDigits(3);
plotTemplate[2].SetDefaultTextSize(textScalePad2 * defaultTextSize);
plotTemplate[2]['X'].SetTitleSize(textScalePad2 * axisTitleSize);
plotTemplate[2]['Y'].SetTitleSize(textScalePad2 * axisTitleSize);
plotTemplate[3].SetDefaultTextSize(textScalePad3 * defaultTextSize);
plotTemplate[3]['X'].SetTitleSize(textScalePad3 * axisTitleSize);
plotTemplate[3]['Y'].SetTitleSize(textScalePad3 * axisTitleSize);
plotTemplate[2]['Y'].SetTitle("").SetTitleSize(0.).SetLabelSize(0.);
plotTemplate[3]['Y'].SetTitle("").SetTitleSize(0.).SetLabelSize(0.);
plotTemplate[2]['X'].SetTickLength(tickLengthPad2);
plotTemplate[3]['X'].SetTickLength(tickLengthPad3);
```

# Creating Your Own Templates
Chances are high you want to create your own template(s) tailored to your own liking. Above it is mentioned that you can load and change the predifined plot templates, but you can also create your very own plot templates from scratch very easy. In genereal template plots must live in a figure group called `"PLOT_TEMPLATES"`. For instance the following lines will generate an example template plot called `"myPlotTemplate"`:
```c++
{ // -----------------------------------------------------------------------
  Plot plotTemplate("myPlotTemplate", "PLOT_TEMPLATES");
  plotManager.AddPlotTemplate(plotTemplate);
} // -----------------------------------------------------------------------
```
The last line is needed to add this new plot template to the plot manager.
Currently this is an empty template which just has the name `"myPlotTemplate"` and is added to the plot manager.
Now in the following we want to add some core features, like the dimensions of the canvas, making the canvas transparent and some good default colors:
```c++
{ // -----------------------------------------------------------------------
  Plot plotTemplate("myPlotTemplate", "PLOT_TEMPLATES");
  plotTemplate.SetDimensions(710, 710, true);
  plotTemplate.SetTransparent();
  plotTemplate[0].SetFrameFill(10, 1001);
  vector<int16_t> goodColors = {kBlack, kBlue + 1, kRed + 1};
  plotTemplate[0].SetDefaultMarkerColors(goodColors);
  plotTemplate[0].SetDefaultLineColors(goodColors);
  plotTemplate[0].SetDefaultFillColors(goodColors);
  plotManager.AddPlotTemplate(plotTemplate);
} // -----------------------------------------------------------------------
```
Note the number in [] stands for the pad. They are, however, not as most things in computing numbered beginning from 0 onward, but start at 1. The number 0 is assigned to global changes which effect all pads. So in the above case since we only have a single pad we could subsitute the 0 with 1 and the result would be identical.  
To see all the possible options take a look at the documentation of the [Plot class](https://scirooplot.github.io/SciRooPlot/Plot_8h_source.html#l00078).