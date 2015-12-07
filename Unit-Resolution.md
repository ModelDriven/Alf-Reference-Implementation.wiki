# Unit Resolution

Since this implementation is not embedded in a UML tool, Alf units are managed
as files. During the static semantic analysis of a unit, if an element of
another unit is referenced, then that unit is parsed into memory on demand from
the file corresponding to the unit in order to continue the checking of the
original unit.

Each Alf unit is expected to be contained in a single file, and each such file
must contain exactly one Alf unit. The files are contained in a directory
structure based on the qualified names of the units.

## The Model Directory

All user unit files corresponding to a single "user model" should be placed in
a <em>model directory</em> structured as described above. By default, the model directory
is the <tt>Models</tt> subdirectory of the installation directory, but this
may be overridden using a command line option.

For example, with the default location for the model directory, a package with the 
qualified name

`'Property Management'::'Data Model'::Properties`

would be expected to be found in the file

`Models/Property Management/Data Model/Properties.alf`

Subunits of `Properties` are then found in the corresponding subdirectory

`Models/Property Management/Data Model/Properties`

The _file_ `Properties.alf` contains the Alf definition for the `Properties` package, while the 
_subdirectory_ `Properties` groups the files for subunits  of that package (e.g., the class 
`Properties::Property` is found in the file `Property.alf` in the `Properties` directory.).

_Note that all characters in an unrestricted name (but not the surrounding 
quote characters) are currently carried over to the file path without change. 
Thus, characters that cannot be supported in file names must be avoided in unit
names._

All namespace declarations are currently expected to resolve to Alf units.
Therefore, only units without namespace declarations are considered to be model
units. The model scope for such units is all the model units within the same
model directory (i.e., "in the same model"). Thus, one model unit may refer to 
another model unit located in the same model directory, without the need for
explicitly importing the other unit. References to any other elements of another
unit requires an import from the other unit (which is done implicitly for
units from the Alf library). Note, however, that any elements imported
into a unit are also available to all subunits without those subunits having to
also import them.

## The Library Directory

The _library directory_ contains Alf unit definitions for the fUML
Foundational Model Library and the Alf Standard Model Library. These units
should not be moved from the library directory structure or changed. By default, 
the library directory is the `Libraries` subdirectory of the installation 
directory, but this may be changed using a command line option or by setting the 
`ALF_LIB` environment variable.

For example, with the default location for the library directory, the standard 
package `Alf::Library::PrimitiveBehaviors` is found in the file 

`Libraries/Alf/Library/PrimitiveBehaviors.alf`

Subunits of `PrimitiveBehaviors` are then found in the corresponding subdirectory

<tt>Libraries/Alf/Library/PrimitiveBehaviors</tt>

## The UML Library Directory

The _UML library directory_ contains compiled versions of the fUML Foundational
Model Library and Alf Standard Model Library implementations, as Eclipse UML2 files.
These files must be kept together in one directory. By default, the UML library
directory is the _UML/Libraries_ subdirectory of the installation
directory, but this may be changed using a command line option or by setting the
_UML_LIB_ environment variable.
