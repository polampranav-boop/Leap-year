#include <iostream>
#include <string>

using namespace std;
int main()
{
   string raptor_prompt_variable_zzyz;
   ?? y;

   raptor_prompt_variable_zzyz ="ENTER YEAR";
   cout << raptor_prompt_variable_zzyz << endl;
   cin >> y;
   if ((y % 4)==0)
   {
      cout << "LEAP YEAR" << endl;   }
   else
   {
      cout << "NOT A LEAP YEAR" << endl;   }

   return 0;
}
