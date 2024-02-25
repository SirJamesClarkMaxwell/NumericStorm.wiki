Parameters class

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