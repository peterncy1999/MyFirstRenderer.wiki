## diffuse 
为了实现Blinn-Phong光照计算，首先需要正确的变换法线(正常变换矩阵逆的转置)<br/>
实现时使用的坐标是经过MV变换后的坐标<br/>
首先先算diffuse，就是用法向量与光源向量点乘<br/>
目前就是用的顶点光照和重心坐标插值<br/>
### 效果
![8426474e9f1a12487b6e1f8c2f6e6fb](https://github.com/peterncy1999/MyFirstRenderer/assets/37617739/c9b6a062-73eb-4597-a5cb-71139443b10f)
## spec
接下来计算半程向量<br/>
踩了个坑：记得控制边界<br/>
贴下部分代码（里边好多debug用的cout注释后还没删除..）<br/>
````cpp
void Render::renderobj(const char* filename, std::vector<std::string> texname, int height, int width, float* zbuffer, Matrix* trans,  HDC hdc) {
	TGA* tex = new TGA();
	tex->read_tga_file (texname[0].c_str());
	tex->flip_vertically();
	obj = new Model(filename);


	Vec3f light_pos(0, 0, 1);

	for (auto i : obj->f) {
		Vec3f av = obj->v[i[0]];
		Vec3f bv = obj->v[i[3]];
		Vec3f cv = obj->v[i[6]];
		Vec3f at = obj->vt[i[1]];
		Vec3f bt = obj->vt[i[4]];
		Vec3f ct = obj->vt[i[7]];
		Vec3f an = obj->vn[i[2]];
		Vec3f bn = obj->vn[i[5]];
		Vec3f cn = obj->vn[i[8]];

		Vec4f world_coords[3] = {
			trans[1] * trans[0] * Vec4f(av, 1),
			trans[1] * trans[0] * Vec4f(bv, 1),
			trans[1] * trans[0] * Vec4f(cv, 1)
		};//MV
		Vec4f norm_coords[3] = {
			(trans[1].inverse().transpose()) * (trans[0].inverse().transpose()) * Vec4f(an, 1),
			(trans[1].inverse().transpose()) * (trans[0].inverse().transpose()) * Vec4f(bn, 1),
			(trans[1].inverse().transpose()) * (trans[0].inverse().transpose()) * Vec4f(cn, 1)
		};//MV
		//std::cout << norm_coords[0].x << ", " << norm_coords[0].y << ", " << norm_coords[0].z << ", " << norm_coords[0].t << std::endl;
		for (int i = 0; i < 3; i++) {
			norm_coords[0].standard();
			norm_coords[1].standard();
			norm_coords[2].standard();
		}
		//std::cout << norm_coords[0].x << ", " << norm_coords[0].y << ", " << norm_coords[0].z << ", " << norm_coords[0].t << std::endl;
		Vec3f norm_coords_vec3[3] = {
			Vec3f(norm_coords[0].x, norm_coords[0].y, norm_coords[0].z),
			Vec3f(norm_coords[1].x, norm_coords[1].y, norm_coords[1].z),
			Vec3f(norm_coords[2].x, norm_coords[2].y, norm_coords[2].z)
		};

		for (int i = 0; i < 3; i++) {
			norm_coords_vec3[0].norm();
			norm_coords_vec3[1].norm();
			norm_coords_vec3[2].norm();
		}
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
		if (screen_coords[0].z> 1 || screen_coords[0].z < -1 || screen_coords[1].z> 1 || screen_coords[1].z < -1 || screen_coords[2].z> 1 || screen_coords[2].z < -1) continue;
		

		
		/*Vec3f n = (Vec3f(world_coords[2].x, world_coords[2].y, world_coords[2].z) - Vec3f(world_coords[0].x, world_coords[0].y, world_coords[0].z))
			^ (Vec3f(world_coords[1].x, world_coords[1].y, world_coords[1].z) - Vec3f(world_coords[0].x, world_coords[0].y, world_coords[0].z));
		n.norm();
		float intensity = n * light_dir;*/
		
		////light_calculate

		Vec3f light_pos_new = Vec3f((trans[1] * Vec4f(light_pos, 1)).x, (trans[1] *  Vec4f(light_pos, 1)).y, (trans[1] *  Vec4f(light_pos, 1)).z);
		//std::cout << light_pos.x << ", " << light_pos.y << ", " << light_pos.z << std::endl;
		Vec3f light_dir[3] = { light_pos_new - world_coords_afterview[0], light_pos_new - world_coords_afterview[1] , light_pos_new - world_coords_afterview[2] };
		Vec3f observe_dir[3] = {world_coords_afterview[0] * -1 ,world_coords_afterview[1] * -1 ,world_coords_afterview[2] * -1 };
		Vec3f half_dir[3] = {
			(light_dir[0] + observe_dir[0]).norm(),
			(light_dir[1] + observe_dir[1]).norm(),
			(light_dir[2] + observe_dir[2]).norm()
		};
		//std::cout << light_dir[0] << ", " << light_dir[1] << ", " << light_dir[2] << std::endl;
		for (int i = 0; i < 3; i++) {
			light_dir[0].norm();
			light_dir[1].norm();
			light_dir[2].norm();
		}
		Vec3f diffuse(norm_coords_vec3[0] * light_dir[0], norm_coords_vec3[1] * light_dir[1], norm_coords_vec3[2] * light_dir[2]);
		Vec3f spec(norm_coords_vec3[0] * half_dir[0], norm_coords_vec3[1] * half_dir[1], norm_coords_vec3[2] * half_dir[2]);
		if (diffuse.x < 0)diffuse.x = 0;
		if (diffuse.y < 0)diffuse.y = 0;
		if (diffuse.z < 0)diffuse.z = 0;
		spec.x = pow(max(spec.x, 0.0), 32);
		spec.y = pow(max(spec.y, 0.0), 32);
		spec.z = pow(max(spec.z, 0.0), 32);
		//std::cout << diffuse.x << ", " << diffuse.y << ", " << diffuse.z << std::endl;
		std::cout << spec.x << ", " << spec.y << ", " << spec.z << std::endl;
		/*
		int b[3] = {
			tex->data[((int)(at.x * (tex->width - 1)) + (int)(at.y * (tex->height - 1)) * tex->width) * tex->bytespp] * intensity,
			tex->data[((int)(bt.x * (tex->width - 1)) + (int)(bt.y * (tex->height - 1)) * tex->width) * tex->bytespp] * intensity,
			tex->data[((int)(ct.x * (tex->width - 1)) + (int)(ct.y * (tex->height - 1)) * tex->width) * tex->bytespp] * intensity
		};
		int g[3] = {
			tex->data[((int)(at.x * (tex->width - 1)) + (int)(at.y * (tex->height - 1)) * tex->width) * tex->bytespp + 1] * intensity,
			tex->data[((int)(bt.x * (tex->width - 1)) + (int)(bt.y * (tex->height - 1)) * tex->width) * tex->bytespp + 1] * intensity,
			tex->data[((int)(ct.x * (tex->width - 1)) + (int)(ct.y * (tex->height - 1)) * tex->width) * tex->bytespp + 1] * intensity
		};
		int r[3] = {
			tex->data[((int)(at.x * (tex->width - 1)) + (int)(at.y * (tex->height - 1)) * tex->width) * tex->bytespp + 2] * intensity,
			tex->data[((int)(bt.x * (tex->width - 1)) + (int)(bt.y * (tex->height - 1)) * tex->width) * tex->bytespp + 2] * intensity,
			tex->data[((int)(ct.x * (tex->width - 1)) + (int)(ct.y * (tex->height - 1)) * tex->width) * tex->bytespp + 2] * intensity
		};
		*/


		//triangle_barycentric(screen_coords, zbuffer ,height, width, hdc, r, g, b);
		triangle_barycentric(screen_coords, zbuffer, height, width, hdc, tex, tex_coords, z_afterview, diffuse+spec);

	}



````
上面代码主要是算diffuse 和 spec<br/>
ambient我在光栅化时直接加的，加了0.1<br/>
修改：发现个bug，光源坐标设定的是世界坐标，所以只要V变换就行了，已修改<br/>
### 效果
![8b4ab3382751ebfc7c469cd08a16722](https://github.com/peterncy1999/MyFirstRenderer/assets/37617739/dc864700-e124-4923-894f-357102981082)
