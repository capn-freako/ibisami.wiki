## Introduction

As of release _v0.9_, you have the option of continuing to edit the example device specific C++ source files by hand, in order to configure them for your particular device, or using the new _model configurator_. You will need to have **Python**, as well as the _PyIBIS-AMI_ package, installed on your system, in order to use the new model configurator. The new model configurator makes it easy to keep the *.AMI files consistent with the DLL/SOs, by deriving both from a common configuration data source. For an example of the new common configuration data source format, see the new [_example/example_tx_config.py_ file](https://github.com/capn-freako/ibisami/blob/master/example/example_tx_config.py).

## Using the Model Configurator

All you need to do, in order to get the new model configurator inserted into your model build flow, is edit and save either the _example/example_tx_config.py_ file, or the _example/example_tx.cpp.em_ file. The _make_ process will then detect that the _example/example_tx.cpp_ file needs to be remade, and will run the configurator to accomplish this. The configurator uses the data in the _example/example_tx_config.py_ file to customize the _example/example_tx.cpp.em_ file, producing the _example/example_tx.cpp_ file as its final output.

If you _don't_ wish to use the new model configurator, simply edit the *.cpp file manually, as usual. As long as you don't touch the *.py or *.em files, it won't be inserted into your build flow.

## Customizing the New Common Configuration Data Source for Your Model

The _example/example_tx_config.py_ file is standard Python code. With the exception of the model base name and description, which are both held in strings, all model configuration information is contained in standard Python dictionaries. There is one dictionary at the top level, called _ami_params_. And it contains two dictionaries:

- _reserved_, which contains those parameters destined for the _Reserved_Parameters_ section of the AMI file, and
- _model_, which contains those parameters destined for the _Model_Specific_ section.

Parameters from either may be used to customize the device specific C++ source file, as per your particular needs. (See the [_example/example_tx.cpp.em_ file](https://github.com/capn-freako/ibisami/blob/master/example/example_tx.cpp.em), as an example. It uses the [EmPy](http://www.alcyone.com/software/empy/) templating system, which allows embedding Python code into an otherwise literate file, using "@()" and "@{}".)