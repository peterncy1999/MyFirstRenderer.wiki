实现了读取简单的obj文件，目前代码只能读v,vt,vn,f， 而且对于f只能读v,vt,vn均存在的情况。
### 代码
````cpp
//Model.h
#pragma once
#include <iostream>
#include <string>
#include <fstream>
#include <sstream>
#include <vector>
#include "Vector.h"
class Model {
public:
	std::vector<Vec3f> v;
	std::vector<Vec3f> vt;
	std::vector<Vec3f> vn;
	std::vector<std::vector<int>> f;
public:
	Model(const char* filename);
	~Model();
};
````
````cpp
//Model.cpp
#include "Model.h"
Model::Model(const char* filename)
{
	std::ifstream readin;
	v.clear();
	vt.clear();
	vn.clear();
	f.clear();
	std::string line;
	readin.open(filename, std::ifstream::in);
	if (readin.fail()) {
		std::cout << "Load OBJ File Failed!!" << std::endl;
		return;
	}
	while (!readin.eof()) {
		std::getline(readin, line);
		std::istringstream iss(line.c_str());
		char useless;
		if (!line.compare(0, 2, "v ")) {
			iss >> useless;
			Vec3f vin;
			for (int i = 0; i < 3; ++i) {
				if (i == 0)iss >> vin.x;
				else if (i == 1) iss >> vin.y;
				else iss >> vin.z;
			}
			v.push_back(vin);
		}
		else if (!line.compare(0, 2, "vt")) {
			iss >> useless;
			iss >> useless;
			Vec3f vin;
			for (int i = 0; i < 3; ++i) {
				if (i == 0)iss >> vin.x;
				else if (i == 1) iss >> vin.y;
				else iss >> vin.z;
			}
			vt.push_back(vin);
		}
		else if (!line.compare(0, 2, "vn")) {
			iss >> useless;
			iss >> useless;
			Vec3f vin;
			for (int i = 0; i < 3; ++i) {
				if (i == 0)iss >> vin.x;
				else if (i == 1) iss >> vin.y;
				else iss >> vin.z;
			}
			vn.push_back(vin);
		}
		else if (!line.compare(0, 2, "f ")) {//只考虑了v,vt,vn都有的情况
			iss >> useless;
			std::vector<int> vin;
			int i, j, k;
			while (iss >> i >> useless >> j >> useless >> k) {
				vin.push_back(i-1);
				vin.push_back(j-1);
				vin.push_back(k-1);
			}
			
			f.push_back(vin);
		}

	}

}

Model::~Model() {}

````
### 效果
使用之前的Bresenham直线算法对[tinyrenderer](https://github.com/ssloy/tinyrenderer)里的obj绘制（注意坐标变换，我用的窗口左上角为0，0）
![3e77b832d0c2df9855c828baa574c91](https://github.com/peterncy1999/MyFirstRenderer/assets/37617739/e1557ed3-bc6e-4d2b-87c5-89ccfe13b640)
### 参考
https://github.com/ssloy/tinyrenderer/tree/f6fecb7ad493264ecd15e230411bfb1cca539a12
https://en.wikipedia.org/wiki/Wavefront_.obj_file