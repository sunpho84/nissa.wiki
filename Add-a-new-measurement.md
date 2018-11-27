# Measurement files

Head up to `src/measures`

If the measure involves fermions, it is convenient to take as an example one of the file in the `fermions` directory. If it does not, take as a reference the `gauge` directory.

- Create two new files, a `cpp` and a `hpp` with the name of the measurement to be added, e.g. `my_cool_measurement.cpp`, and place them in `src/operations/fermions` or `src/operations/`
- Add them to the `Makefile.am`

# Data structures

The file `.hpp` must contain the structures which list all parameters of the measure. A fermionic measure inherit from `base_fermionic_meas_t`, hence it comes with a set of predefined pars, such as `nhits`, `ncopies`, `itheory` etc. Give a proper name to the structure, e.g. `my_new_meas_pars_t` and rename all relevant methods.

To add a new variable, you need to
- Add the variable itself, placing e.g. `double my_new_var;` in the struct
- Add a predefined value, to be used if the input file does not list it, by adding a method: 
```
double def_my_new_var()
{
  return 0.124134;
}
```
- Include the variable in the `is_nonstandard` method, which check if the variables has the default value
- Add it to the initialization, i.e. in the constructor, `my_new_meas_pars_t()`, *taking care to put in the correct order as they are listed in the `struct*` to avoid complains at compile time

Now go to the `.cpp` corresponding file, where the method `get_str` is implemented, and insert a new line at the proper point, to print the variable, checking the default value or bypassing the check if required:

`    if(my_new_var!=def_my_new_var() or full) os<<" MyNewVar\t=\t"<<mynew_var<<"\n";`

# Tokenizer.lpp

TO BE FINISHEd