The "onThrottleChange" event is fired when the inflight global throttle is changed.



***

### Example on have to subscribe to the event:

public void onStart()
{
	onThrottleChangeEvent = GameEvents.FindEvent<EventVoid>("onThrottleChange");

	if (onThrottleChangeEvent != null)
	{
		onThrottleChangeEvent.Add(myMethod);
	}
}

private void myMethod()
{
	//Some method to run when the throttle changes
}

private void OnDestroy()
{
	if (onThrottleChangeEvent != null) onThrottleChangeEvent.Remove(EventDebugger);
}
***

