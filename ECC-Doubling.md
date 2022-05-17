```
#include <iostream>
#include <vector>
#include <algorithm>
#include <limits>
#include <functional>
using namespace std;
pair<int, int> ecc(pair<int, int> G, int a, int p) {
	pair<int, int> lamda = pair(3 * G.first*G.first + a, 2 * G.second);
	int iam = lamda.first % p;
	for (int i = 1; i < p; i++) {
		if ((lamda.second *i) % p == 1) {
			lamda.second = i;
			break;
		}
	}
	iam *= (lamda.second % p);
	iam %= p;

	pair<int, int> res = pair(1, 1);

	res.first = remainder((iam* iam - 2 * G.first), p);
	res.second = remainder(iam*(G.first - res.first) - G.second, p);
	return res;
}
```