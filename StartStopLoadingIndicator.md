# Start/Stop method of TFMXLoadingIndicator

Adds a TFMXLoadingIndicator on the Form.<br>

add a button on form, set text property to "Start/Stop", name property to btnStartStop<br>
double click the button, add event code:<br>

```pascal
procedure TForm1.btnStartStopClick(Sender: TObject);
begin
  if FMXLoadingIndicator1.Running then
    FMXLoadingIndicator1.Stop
  else
    FMXLoadingIndicator1.Start;
end;
```

press F9, run the application, click "Start/Stop" button

![Start Stop FMXLoadingIndicator](images/StartStopFMXLoadingIndicator.gif)

**There's a new property "Active", you also can use thins property in the "Property Inspector" the start/stop the animation.**