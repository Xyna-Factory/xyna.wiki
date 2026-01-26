

The application "XynaPropertyMgmt" provides tools for accessing and creating Xyna Properties (see [[Editing Xyna Property]]).

= xfmg.xods.configuration.parameter.BehaviourIfPropertyNotSet
Configures how the Get()-Method acts if the named Xyna Property does not exist yet.

=== xfmg.xods.configuration.parameter.UseValue
Sets the configured value in the XMOM object for the property in the workflow, but does not actually create the property.

=== xfmg.xods.configuration.parameter.ThrowException
Throws an exception

=== xfmg.xods.configuration.parameter.CreateProperty
Creates the Xyna Property


= xfmg.xods.configuration.XynaProperty
All subclass-objects of xfmg.xods.configuration.XynaProperty can only be created in a Constant declaration, not a Mapping.
Typical usage would be a Mapping like this:
* Input = xfmg.xods.configuration.XynaPropertyString, which is initialized as a Constant, providing the property name and BehaviourIfPropertyNotSet.
* Output = base.text
* A Mapping formula line which maps the text-attribute of the base.Text output object to the function call XynaPropertyString.get()

=== xfmg.xods.configuration.XynaPropertyBoolean
The Property is mapped to a Boolean value.

=== xfmg.xods.configuration.XynaPropertyInteger
The Property is mapped to an Integer value.

=== xfmg.xods.configuration.XynaPropertyLong
The Property is mapped to a Long value.

=== xfmg.xods.configuration.XynaPropertyString
The Property is mapped to a String value.

=== xfmg.xods.configuration.XynaPropertyCustomizable
Allows to configure the default value. The Property is mapped to a String value.
