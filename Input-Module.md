# Input Module

## Description and quick example

The Input Module provides a way to map inputs to beasts. Let's say you want to turn all beasts who jump, purple. This Module allows you to do that. Here's the code for what I exactly just said:


```cs
using InputModule;

void AssignCallback()
{
	// for keyboards
	InputManager.onInput(Input.space).bind(delegate(Actor beast)
	{
		beast.primaryColor = Color.magenta;
	});
	// for controllers
	InputManager.onInput(Input.buttonsouth).bind(delegate(Actor beast)
	{
		beast.primaryColor = Color.magenta;
	});
}
```