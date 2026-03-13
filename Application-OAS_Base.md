
How to use the Oas_Base application application on a running Xyna server is explained here: 
[[OAS Specifications Generation and Import]]

## Generating Oas Applications Offline

Oas applications can also be generated without a running Xyna server.

For this, you need to have cloned the xyna-factory source code: https://github.com/Xyna-Factory/xyna-factory

As an example, we assume that the xyna-factory was cloned in directory "devel/xyna-factory". 

We create a new empty directory "devel/oas-test" and place the following files in it:
* The yaml-file "xyna_ping_v1.2.yaml" from [[OAS Specifications Generation and Import]] 
* The ant-script given below:

<details>
<summary>xyna_ping_v1.2.yaml</summary>

```
<?xml version="1.0" encoding="UTF-8"?>
<project name="build" default="build" basedir=".">

	<property name="module.dir" value="../xyna-factory/modules" />
    <property name="oas.dir" value="${module.dir}/xfmg/oas" />

	<taskdef resource="net/sf/antcontrib/antcontrib.properties">
		<classpath>
			<pathelement location="${common.xyna.lib.dir}/ant-contrib.jar" />
		</classpath>
	</taskdef>

    <import file="${oas.dir}/oasMacros.xml" />

	<target name="build">
        <xmlproperty file="${oas.dir}/application.xml" />
        <buildoasapp oas.dir="${oas.dir}" yaml="${basedir}/xyna_ping_v1.2.yaml" type="all" target="." version="${Application(versionName)}" />
	</target>

</project>
```

</details>

Execute the script in the same directory with the command "ant".

You should see that the zip-files with the Oas applications for "Xyna Ping" have been generated in the same directory.
