**Parameters**

The Parameters class template provides a simple container for holding a set of parameters and their associated error. It provides methods for retrieving the parameters, their error, and accessing a specific parameter by index.

The template parameter parameter_size determines the number of parameters that can be stored. The member types are value_type, which is an array of doubles with parameter_size elements, and reference, which is a reference to a double in the parameter set. There is also a const_reference, which is a const reference to a double in the parameter set.

The member functions are:

Parameters(): Default constructor, initializes the parameter set to all zeros and sets the error to -1.
Parameters(std::array<double, parameter_size> parameters): Constructs a Parameters object with the specified parameters.
std::array<double, parameter_size> getParameters() const: Returns the parameters of the object.
double getError() const: Returns the error associated with the parameters.
double& operator[](int index) noexcept: Returns a reference to the parameter at the specified index.
const double& operator[](int index) const noexcept: Returns a const reference to the parameter at the specified index.


An example usage is:

#include "Parameters.hpp"

int main()
{
    // Create a Parameters object with 3 parameters
    Parameters<3> params = {1.0, 2.0, 3.0};

    // Get the parameters
    std::array<double, 3> param_array = params.getParameters();
    std::cout << "Parameters: " << param_array[0] << ", " << param_array[1] << ", " << param_array[2] << std::endl;

    // Get the error
    double error = params.getError();
    std::cout << "Error: " << error << std::endl;

    // Access a parameter by index
    double& param_ref = params[0];
    param_ref = 4.0;
    std::cout << "Parameter 0: " << param_ref << std::endl;

    return 0;
}