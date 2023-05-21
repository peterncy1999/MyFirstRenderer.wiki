shadowmap在学习的时候感觉是一个很简单的算法，但自己动手实现时才发现有好多地方要考虑<br/>
### 获取shadowmap
首先在光源位置进行渲染，只把深度信息存下来<br/>
````cpp
void Render::get_shadowmap(const char* filename, int height, int width, float* zbuffer, Matrix* trans, Vec3f light_pos ,HDC hdc) {
	
	obj = new Model(filename);


	for (auto i : obj->f) {
		Vec3f av = obj->v[i[0]];
		Vec3f bv = obj->v[i[3]];
		Vec3f cv = obj->v[i[6]];


		Vec4f world_coords[3] = {
			trans[3] * trans[0] * Vec4f(av, 1),
			trans[3] * trans[0] * Vec4f(bv, 1),
			trans[3] * trans[0] * Vec4f(cv, 1)
		};//MV

		//std::cout << norm_coords_vec3[0].x << ", " << norm_coords_vec3[0].y << ", " << norm_coords_vec3[0].z << std::endl;

		Vec3f world_coords_afterview[3] = {
			Vec3f(world_coords[0].x, world_coords[0].y, world_coords[0].z),
			Vec3f(world_coords[1].x, world_coords[1].y, world_coords[1].z),
			Vec3f(world_coords[2].x, world_coords[2].y, world_coords[2].z)
		};



		world_coords[0] = trans[2] * world_coords[0];
		world_coords[1] = trans[2] * world_coords[1];
		world_coords[2] = trans[2] * world_coords[2];

		for (int i = 0; i < 3; i++) {
			world_coords[0].standard();
			world_coords[1].standard();
			world_coords[2].standard();
		}
		//P
		//std::cout << world_coords[0].x << ", " << world_coords[0].y << ", " << world_coords[0].z << std::endl;
		//std::cout << "------------" << std::endl;
		Vec3f screen_coords[3] = {
			Vec3f(width / 2 - world_coords[0].x * width / 2 , world_coords[0].y * height / 2 + height / 2, world_coords[0].z),
			Vec3f(width / 2 - world_coords[1].x * width / 2 , world_coords[1].y * height / 2 + height / 2, world_coords[1].z),
			Vec3f(width / 2 - world_coords[2].x * width / 2 , world_coords[2].y * height / 2 + height / 2, world_coords[2].z)
		};
		//std::cout << screen_coords[0].x << ", " << screen_coords[0].y << ", " << screen_coords[0].z << std::endl;
		//std::cout << screen_coords[1].x << ", " << screen_coords[1].y << ", " << screen_coords[1].z << std::endl;
		//std::cout << screen_coords[2].x << ", " << screen_coords[2].y << ", " << screen_coords[2].z << std::endl;

		if (screen_coords[0].x > width || screen_coords[1].x > width || screen_coords[2].x > width || screen_coords[0].y > height || screen_coords[1].y > height || screen_coords[2].y > height) continue;
		if (screen_coords[0].z > 1 || screen_coords[0].z < -1 || screen_coords[1].z> 1 || screen_coords[1].z < -1 || screen_coords[2].z> 1 || screen_coords[2].z < -1) continue;
		
		Vec2i boxmin((min(min(screen_coords[0].x, screen_coords[1].x), screen_coords[2].x)), (min(min(screen_coords[0].y, screen_coords[1].y), screen_coords[2].y)));
		Vec2i boxmax((max(max(screen_coords[0].x, screen_coords[1].x), screen_coords[2].x)), (max(max(screen_coords[0].y, screen_coords[1].y), screen_coords[2].y)));
		Vec3f P;
		P.z = 0;
		for (P.x = boxmin.x; P.x <= boxmax.x; P.x++) {
			for (P.y = boxmin.y; P.y <= boxmax.y; P.y++) {
				Vec3f baryPara = getBarCor(screen_coords, Vec2i(P.x, P.y));
				if (baryPara.x < 0 || baryPara.y < 0 || baryPara.z < 0) continue;
				P.z = 0;

				Vec3f tex_insertcord;
				Vec3f insert_para;
				insert_para.x = baryPara.x / world_coords_afterview[0].z;
				insert_para.y = baryPara.y / world_coords_afterview[1].z;
				insert_para.z = baryPara.z / world_coords_afterview[2].z;


				Vec3f cor_insertcord;
				cor_insertcord.x = world_coords_afterview[0].x * insert_para.x / (insert_para.x + insert_para.y + insert_para.z)
					+ world_coords_afterview[1].x * insert_para.y / (insert_para.x + insert_para.y + insert_para.z)
					+ world_coords_afterview[2].x * insert_para.z / (insert_para.x + insert_para.y + insert_para.z);
				cor_insertcord.y = world_coords_afterview[0].y * insert_para.x / (insert_para.x + insert_para.y + insert_para.z)
					+ world_coords_afterview[1].y * insert_para.y / (insert_para.x + insert_para.y + insert_para.z)
					+ world_coords_afterview[2].y * insert_para.z / (insert_para.x + insert_para.y + insert_para.z);
				cor_insertcord.z = world_coords_afterview[0].z * insert_para.x / (insert_para.x + insert_para.y + insert_para.z)
					+ world_coords_afterview[1].z * insert_para.y / (insert_para.x + insert_para.y + insert_para.z)
					+ world_coords_afterview[2].z * insert_para.z / (insert_para.x + insert_para.y + insert_para.z);
				P.z = cor_insertcord.z;
				//std::cout << r << ", " << g << ", " << b << std::endl;

				//std::cout << r << ", " << g << ", " << b << std::endl;
				//std::cout <<"-----------" << std::endl;
				if (zbuffer[int(P.x + P.y * width)] < P.z) {
					zbuffer[int(P.x + P.y * width)] = P.z;
				}
			}
		}

	}


}
````
### 在相机位置渲染
之后回到在相机位置进行渲染，这部分之前以为很简单，但实现起来发现有许多问题<br/>
我这个渲染器的代码逻辑是对obj文件的每一面的顶点等信息先进行MVP变换，再送入光栅化函数中进行重心插值，每一像素贴纹理计算光照<br/>
那么问题在于，我shadowmap是在光源进行的光栅化，现在是在相机位置进行的光栅化，两者怎么对应起来呢？<br/>
我的方法是：<br/>
1. 在相机位置渲染时，对于每一像素通过重心坐标和透视插值，找到该像素在P变换之前对应的坐标；<br/>
2. 对这个坐标进行V的逆变换，然后进行光源视角的VP变换，就可以映射到shadowmap上比较深度<br/>
感觉比较暴力，但暂时还没想到其他有效的方法...<br/>
````cpp
void Render::renderwithshadow_norm(const char* filename, std::vector<std::string> texname, int height, int width, float* zbuffer, float* shadowMap, Vec3f light_pos, Matrix* trans, HDC hdc) {
	TGA* tex_diffuse = new TGA();
	tex_diffuse->read_tga_file(texname[0].c_str());
	tex_diffuse->flip_vertically();
	std::cout << texname[0].c_str() << std::endl;
	TGA* tex_spec = new TGA();
	tex_spec->read_tga_file(texname[1].c_str());
	tex_spec->flip_vertically();
	std::cout << texname[1].c_str() << std::endl;
	TGA* tex_glow = new TGA();
	tex_glow->read_tga_file(texname[2].c_str());
	tex_glow->flip_vertically();
	std::cout << texname[2].c_str() << std::endl;
	TGA* tex_norm = new TGA();
	tex_norm->read_tga_file(texname[3].c_str());
	tex_norm->flip_vertically();
	TGA* tex[4] = { tex_diffuse, tex_spec, tex_glow , tex_norm };
	obj = new Model(filename);

	for (auto i : obj->f) {
		Vec3f av = obj->v[i[0]];
		Vec3f bv = obj->v[i[3]];
		Vec3f cv = obj->v[i[6]];
		Vec3f at = obj->vt[i[1]];
		Vec3f bt = obj->vt[i[4]];
		Vec3f ct = obj->vt[i[7]];


		Vec4f world_coords[3] = {
			trans[1] * trans[0] * Vec4f(av, 1),
			trans[1] * trans[0] * Vec4f(bv, 1),
			trans[1] * trans[0] * Vec4f(cv, 1)
		};//MV

		//std::cout << norm_coords_vec3[0].x << ", " << norm_coords_vec3[0].y << ", " << norm_coords_vec3[0].z << std::endl;
		Vec3f tex_coords[3] = { at, bt, ct };
		Vec3f world_coords_afterview[3] = {
			Vec3f(world_coords[0].x, world_coords[0].y, world_coords[0].z),
			Vec3f(world_coords[1].x, world_coords[1].y, world_coords[1].z),
			Vec3f(world_coords[2].x, world_coords[2].y, world_coords[2].z)
		};

		Vec3f z_afterview(world_coords[0].z, world_coords[1].z, world_coords[2].z);

		world_coords[0] = trans[2] * world_coords[0];
		world_coords[1] = trans[2] * world_coords[1];
		world_coords[2] = trans[2] * world_coords[2];

		for (int i = 0; i < 3; i++) {
			world_coords[0].standard();
			world_coords[1].standard();
			world_coords[2].standard();
		}
		//P
		//std::cout << world_coords[0].x << ", " << world_coords[0].y << ", " << world_coords[0].z << std::endl;
		//std::cout << "------------" << std::endl;
		Vec3f screen_coords[3] = {
			Vec3f(width / 2 - world_coords[0].x * width / 2 , world_coords[0].y * height / 2 + height / 2, world_coords[0].z),
			Vec3f(width / 2 - world_coords[1].x * width / 2 , world_coords[1].y * height / 2 + height / 2, world_coords[1].z),
			Vec3f(width / 2 - world_coords[2].x * width / 2 , world_coords[2].y * height / 2 + height / 2, world_coords[2].z)
		};
		//std::cout << screen_coords[0].x << ", " << screen_coords[0].y << ", " << screen_coords[0].z << std::endl;
		//std::cout << screen_coords[1].x << ", " << screen_coords[1].y << ", " << screen_coords[1].z << std::endl;
		//std::cout << screen_coords[2].x << ", " << screen_coords[2].y << ", " << screen_coords[2].z << std::endl;

		if (screen_coords[0].x > width || screen_coords[1].x > width || screen_coords[2].x > width || screen_coords[0].y > height || screen_coords[1].y > height || screen_coords[2].y > height) continue;
		if (screen_coords[0].z > 1 || screen_coords[0].z < -1 || screen_coords[1].z> 1 || screen_coords[1].z < -1 || screen_coords[2].z> 1 || screen_coords[2].z < -1) continue;

		Vec3f light_pos_new = Vec3f((trans[1] * Vec4f(light_pos, 1)).x, (trans[1] * Vec4f(light_pos, 1)).y, (trans[1] * Vec4f(light_pos, 1)).z);
		rasterization_norm_shadow(screen_coords, zbuffer, height, width, hdc, tex, tex_coords, z_afterview, light_pos_new, trans, world_coords_afterview, shadowMap);
	}


}
````
````cpp
void rasterization_norm_shadow(Vec3f* vertex, float* zbuffer, int height, int width, HDC hdc, TGA** tex, Vec3f* texcord, Vec3f z_afterview, Vec3f lightPos, Matrix* trans, Vec3f* world_coords_afterview, float* shadowMap) {
	Vec2i boxmin((min(min(vertex[0].x, vertex[1].x), vertex[2].x)), (min(min(vertex[0].y, vertex[1].y), vertex[2].y)));
	Vec2i boxmax((max(max(vertex[0].x, vertex[1].x), vertex[2].x)), (max(max(vertex[0].y, vertex[1].y), vertex[2].y)));
	Vec3f P;
	P.z = 0;
	for (P.x = boxmin.x; P.x <= boxmax.x; P.x++) {
		for (P.y = boxmin.y; P.y <= boxmax.y; P.y++) {
			Vec3f baryPara = getBarCor(vertex, Vec2i(P.x, P.y));
			if (baryPara.x < 0 || baryPara.y < 0 || baryPara.z < 0) continue;

			Vec3f tex_insertcord;
			Vec3f insert_para;

			insert_para.x = baryPara.x / z_afterview.x;
			insert_para.y = baryPara.y / z_afterview.y;
			insert_para.z = baryPara.z / z_afterview.z;
		
			tex_insertcord.x = texcord[0].x * insert_para.x / (insert_para.x + insert_para.y + insert_para.z)
				+ texcord[1].x * insert_para.y / (insert_para.x + insert_para.y + insert_para.z)
				+ texcord[2].x * insert_para.z / (insert_para.x + insert_para.y + insert_para.z);
			tex_insertcord.y = texcord[0].y * insert_para.x / (insert_para.x + insert_para.y + insert_para.z)
				+ texcord[1].y * insert_para.y / (insert_para.x + insert_para.y + insert_para.z)
				+ texcord[2].y * insert_para.z / (insert_para.x + insert_para.y + insert_para.z);
			
			Vec3f cor_insertcord;
			cor_insertcord.x = world_coords_afterview[0].x * insert_para.x / (insert_para.x + insert_para.y + insert_para.z)
				+ world_coords_afterview[1].x * insert_para.y / (insert_para.x + insert_para.y + insert_para.z)
				+ world_coords_afterview[2].x * insert_para.z / (insert_para.x + insert_para.y + insert_para.z);
			cor_insertcord.y = world_coords_afterview[0].y * insert_para.x / (insert_para.x + insert_para.y + insert_para.z)
				+ world_coords_afterview[1].y * insert_para.y / (insert_para.x + insert_para.y + insert_para.z)
				+ world_coords_afterview[2].y * insert_para.z / (insert_para.x + insert_para.y + insert_para.z);
			cor_insertcord.z = world_coords_afterview[0].z * insert_para.x / (insert_para.x + insert_para.y + insert_para.z)
				+ world_coords_afterview[1].z * insert_para.y / (insert_para.x + insert_para.y + insert_para.z)
				+ world_coords_afterview[2].z * insert_para.z / (insert_para.x + insert_para.y + insert_para.z);
			P.z = cor_insertcord.z;

			Vec4f cor_insert(cor_insertcord, 1);
			Vec4f changetolight = trans[3] * (trans[1].inverse()) * cor_insert;
			int screen_coords_x = width / 2 - (trans[2] * changetolight).norm().x * width / 2;
			int screen_coords_y = height / 2 + (trans[2] * changetolight).norm().y * height / 2;
			//std::cout << screen_coords_x << ", " << screen_coords_y << std::endl;



			Vec4f norm;
			norm.x = tex[3]->data[((int)(tex_insertcord.x * (tex[3]->width - 1)) + (int)(tex_insertcord.y * (tex[3]->height - 1)) * tex[3]->width) * tex[3]->bytespp];
			norm.y = tex[3]->data[((int)(tex_insertcord.x * (tex[3]->width - 1)) + (int)(tex_insertcord.y * (tex[3]->height - 1)) * tex[3]->width) * tex[3]->bytespp+1];
			norm.z = tex[3]->data[((int)(tex_insertcord.x * (tex[3]->width - 1)) + (int)(tex_insertcord.y * (tex[3]->height - 1)) * tex[3]->width) * tex[3]->bytespp+2];
			norm.t = 1;

			norm = (trans[1].inverse().transpose()) * (trans[0].inverse().transpose()) * norm;
			norm.standard();
			Vec3f norm_vec3(norm.x, norm.y, norm.z);
			norm_vec3.norm();

			Vec3f light_dir( lightPos.x - cor_insertcord.x, lightPos.y - cor_insertcord.y, lightPos.z - cor_insertcord.z);
			Vec3f observe_dir(cor_insertcord.x * -1 ,cor_insertcord.y * -1 ,cor_insertcord.z * -1 );
			Vec3f half_dir(light_dir.x + observe_dir.x, light_dir.y + observe_dir.y, light_dir.z + observe_dir.z);
			light_dir.norm();
			observe_dir.norm();
			half_dir.norm();

			float diffuse = norm_vec3 * light_dir + 0.4;
			float spec = norm_vec3 * half_dir;
			float glow = 5;
			if (diffuse < 0)diffuse= 0;
			spec= pow(max(spec, 0.0), 32);



			//std::cout << light << std::endl;
			int b = tex[0]->data[((int)(tex_insertcord.x * (tex[0]->width - 1)) + (int)(tex_insertcord.y * (tex[0]->height - 1)) * tex[0]->width) * tex[0]->bytespp] * diffuse;
			int g = tex[0]->data[((int)(tex_insertcord.x * (tex[0]->width - 1)) + (int)(tex_insertcord.y * (tex[0]->height - 1)) * tex[0]->width) * tex[0]->bytespp + 1] * diffuse;
			int r = tex[0]->data[((int)(tex_insertcord.x * (tex[0]->width - 1)) + (int)(tex_insertcord.y * (tex[0]->height - 1)) * tex[0]->width) * tex[0]->bytespp + 2] * diffuse;

			//std::cout << r << ", " << g << ", " << b << std::endl;


			b += tex[1]->data[((int)(tex_insertcord.x * (tex[1]->width - 1)) + (int)(tex_insertcord.y * (tex[1]->height - 1)) * tex[1]->width) * tex[1]->bytespp] * spec;
			g += tex[1]->data[((int)(tex_insertcord.x * (tex[1]->width - 1)) + (int)(tex_insertcord.y * (tex[1]->height - 1)) * tex[1]->width) * tex[1]->bytespp + 1] * spec;
			r += tex[1]->data[((int)(tex_insertcord.x * (tex[1]->width - 1)) + (int)(tex_insertcord.y * (tex[1]->height - 1)) * tex[1]->width) * tex[1]->bytespp + 2] * spec;
			//std::cout << r << ", " << g << ", " << b << std::endl;


			b += tex[2]->data[((int)(tex_insertcord.x * (tex[2]->width - 1)) + (int)(tex_insertcord.y * (tex[2]->height - 1)) * tex[2]->width) * tex[2]->bytespp] * glow;
			g += tex[2]->data[((int)(tex_insertcord.x * (tex[2]->width - 1)) + (int)(tex_insertcord.y * (tex[2]->height - 1)) * tex[2]->width) * tex[2]->bytespp + 1] * glow;
			r += tex[2]->data[((int)(tex_insertcord.x * (tex[2]->width - 1)) + (int)(tex_insertcord.y * (tex[2]->height - 1)) * tex[2]->width) * tex[2]->bytespp + 2] * glow;
			//std::cout << r << ", " << g << ", " << b << std::endl;
			//std::cout <<"-----------" << std::endl;


			if (zbuffer[int(P.x + P.y * width)] < P.z) {
				zbuffer[int(P.x + P.y * width)] = P.z;
				//std::cout << zbuffer[int(P.x + P.y * height)] << std::endl;
				if (shadowMap[int(screen_coords_x + screen_coords_y * width)] > changetolight.z) {
					int b = tex[0]->data[((int)(tex_insertcord.x * (tex[0]->width - 1)) + (int)(tex_insertcord.y * (tex[0]->height - 1)) * tex[0]->width) * tex[0]->bytespp] * 0.4;
					int g = tex[0]->data[((int)(tex_insertcord.x * (tex[0]->width - 1)) + (int)(tex_insertcord.y * (tex[0]->height - 1)) * tex[0]->width) * tex[0]->bytespp + 1] * 0.4;
					int r = tex[0]->data[((int)(tex_insertcord.x * (tex[0]->width - 1)) + (int)(tex_insertcord.y * (tex[0]->height - 1)) * tex[0]->width) * tex[0]->bytespp + 2] * 0.4;
					SetPixel(hdc, P.x, P.y, RGB(min(r, 255), min(g, 255), min(b, 255)));
					continue;
				}
				SetPixel(hdc, P.x, P.y, RGB(min(r, 255), min(g, 255), min(b, 255)));
			}
		}
	}
}
````
### 效果
![207228d015051da1a047ee65eaa1f9b](https://github.com/peterncy1999/MyFirstRenderer/assets/37617739/5e9b48dd-df81-423e-8b1e-27eda72db15d)



