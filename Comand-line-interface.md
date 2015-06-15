# Flags

Flags allow conditional includes of XML fragments. The flags are checked in *\<if\>* tags.

Example:
````sh
./lms --flags=norender,fun
```` 

Now the flags *norender* and *fun* are set. In XML you can check them like this:

````
<if set="fun">
  <include src="fun.xml" />
</if>

<if notSet="norender">
  <module>image_renderer</module>
</if>
````
