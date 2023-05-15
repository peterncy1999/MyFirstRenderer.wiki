* zbuffer判断深度大小来决定是否draw,目前渲染过程干脆直接写到一个Render类里了。
* 实现读取tga文件，这部分主要参考了[wiki](https://en.wikipedia.org/wiki/Truevision_TGA)和[tinyrenderer](https://github.com/ssloy/tinyrenderer)
* 实现纹理映射
````cpp
//Render.h
class Render {
public:
	Model* obj;
public:
	void Render::renderobj(const char* filename, const char* texname, int height, int width, HDC hdc);
};
//Render.cpp
void Render::renderobj(const char* filename, const char* texname, int height, int width, HDC hdc) {
	TGA* tex = new TGA();
	tex->read_tga_file(texname);
	tex->flip_vertically();
	obj = new Model(filename);
	float* zbuffer = new float[width * height];
	for (int i = 0; i < width * height; ++i)  zbuffer[i] = std::numeric_limits<float>::lowest();
	Vec3f light_dir(0, 0, -1); // define light_dir
	for (auto i : obj->f) {
		Vec3f av = obj->v[i[0]];
		Vec3f bv = obj->v[i[3]];
		Vec3f cv = obj->v[i[6]];
		Vec3f at = obj->vt[i[1]];
		Vec3f bt = obj->vt[i[4]];
		Vec3f ct = obj->vt[i[7]];
		Vec3f screen_coords[3] = { 
			Vec3f(width / 2 + av.x * width / 2, height / 2 - av.y * height / 2, av.z),
			Vec3f(width / 2 + bv.x * width / 2, height / 2 - bv.y * height / 2, bv.z),
			Vec3f(width / 2 + cv.x * width / 2, height / 2 - cv.y * height / 2, cv.z),
		};
		Vec3f world_coords[3] = { av, bv, cv };
		Vec3f n = (world_coords[2] - world_coords[0]) ^ (world_coords[1] - world_coords[0]);
		n.norm();
		float intensity = n * light_dir;
		int b[3] = {
			tex->data[((int)(at.x * tex->width) + (int)(at.y * tex->height) * tex->width) * tex->bytespp] * intensity,
			tex->data[((int)(bt.x * tex->width) + (int)(bt.y * tex->height) * tex->width) * tex->bytespp] * intensity,
			tex->data[((int)(ct.x * tex->width) + (int)(ct.y * tex->height) * tex->width) * tex->bytespp] * intensity
		};
		int g[3] = {
			tex->data[((int)(at.x * tex->width) + (int)(at.y * tex->height) * tex->width) * tex->bytespp + 1] * intensity,
			tex->data[((int)(bt.x * tex->width) + (int)(bt.y * tex->height) * tex->width) * tex->bytespp + 1] * intensity,
			tex->data[((int)(ct.x * tex->width) + (int)(ct.y * tex->height) * tex->width) * tex->bytespp + 1] * intensity
		};
		int r[3] = {
			tex->data[((int)(at.x * tex->width) + (int)(at.y * tex->height) * tex->width) * tex->bytespp + 2] * intensity,
			tex->data[((int)(bt.x * tex->width) + (int)(bt.y * tex->height) * tex->width) * tex->bytespp + 2] * intensity,
			tex->data[((int)(ct.x * tex->width) + (int)(ct.y * tex->height) * tex->width) * tex->bytespp + 2] * intensity
		};
		triangle_barycentric(screen_coords, zbuffer ,height, width, hdc, r, g, b);

	}


}
````
````cpp
void triangle_barycentric(Vec3f* vertex, float* zbuffer, int height, int width, HDC hdc, int* r, int* g, int* b) {
	Vec2i boxmin( (min(min(vertex[0].x, vertex[1].x), vertex[2].x)), (min(min(vertex[0].y, vertex[1].y), vertex[2].y)));
	Vec2i boxmax(( max(max(vertex[0].x, vertex[1].x), vertex[2].x)), (max(max(vertex[0].y, vertex[1].y), vertex[2].y)));
	Vec3f P;
	P.z = 0;
	for (P.x = boxmin.x; P.x <= boxmax.x; P.x++) {
		for (P.y = boxmin.y; P.y <= boxmax.y; P.y++) {
			Vec3f baryPara = getBarCor(vertex, Vec2i(P.x,P.y));
			if (baryPara.x < 0 || baryPara.y < 0 || baryPara.z < 0) continue;
			P.z = 0;
			P.z = vertex[0].z * baryPara.x + vertex[1].z * baryPara.y + vertex[2].z * baryPara.z;
			int red= r[0] * baryPara.x + r[1] * baryPara.y + r[2] * baryPara.z;
			int green = g[0] * baryPara.x + g[1] * baryPara.y + g[2] * baryPara.z;
			int blue = b[0] * baryPara.x + b[1] * baryPara.y + b[2] * baryPara.z;

			if (zbuffer[int(P.x + P.y * width)] < P.z) {
				zbuffer[int(P.x + P.y * width)] = P.z;
				//std::cout << zbuffer[int(P.x + P.y * height)] << std::endl;
				SetPixel(hdc, P.x, P.y, RGB(red, green, blue));
			}
		}
	}
}
````
纹理映射时踩了许多坑，经过半天痛苦debug，发现是取整带来的错误，一定要注意在哪一步进行取整
### 效果
用的tinyrenderer里的迪亚波罗模型，纹理只贴了diffuse，加了个简单光照<br/>
目前先用的顶点颜色插值，uv上插值之后再写<br/>
![c162672915630b59290b6595a142eba](https://github.com/peterncy1999/MyFirstRenderer/assets/37617739/24ae371c-b9ec-41ad-8839-22b72b9324a9)
### 参考
https://en.wikipedia.org/wiki/Truevision_TGA<br/>
https://github.com/ssloy/tinyrenderer/wiki/Lesson-3:-Hidden-faces-removal-(z-buffer)

