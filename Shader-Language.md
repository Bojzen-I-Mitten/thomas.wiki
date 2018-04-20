# Shader Overview
Thomas uses the Microsoft [Effects11](https://github.com/Microsoft/FX11) library to create shaders. These shaders are created from effect files (.fx) and can contain multiple passes and techniques.

## Utility functions and variables
By including ```<ThomasCG.hlsl>``` the effect file gain access to a large amount of built-in functions and variables that are standard for most effects. When creating an effect file ThomasCG.hlsl should almost always be included.
Internally ThomasCG.hlsl includes ThomasShaderVariables.hlsl that contains standard variables used for binding frame-, camera- and object-data to the effect.
Include files should always use the .hlsl file format to differentiate from effect files. Use <> to include from the FXInclude folder and "" to include relative to the effect file.
Please check ThomasCG.hlsl & ThomasShaderVariables.hlsl for more information.

## Vertex information and input assembly
The input assembly is auto-generated based on the vertex input struct. The vertex input struct is commonly named ```appdata``` The engine automagically uses the semantics that is defined in together with the variables to only send the data that is necessary for the vertex shader. There are multiple pre-defined appdata structs defined inside ThomasCG.hlsl that should cover most cases.

## Global Variables
global variables are the ones that are available to the engine. all variables defined outside functions are defined as global. If a variable is not placed inside a cbuffer they will be added to the default buffer

## Material variables
Material variables are available to be customized from the material editor. These need to be defined inside a cbuffer called ```MATERIAL_PROPERTIES```
If THOMASCG.hlsl is included they can also be placed between the ```PROPERTIES_START``` & ```PROPERTIES_END``` macros. All textures that are defined in the effect will be visible in the editor.
```hlsl
PROPERTIES_START //macro: cbuffer MATERIAL_PROPERTIES : register(b0) {
float4 color : COLOR; //The COLOR semantic makes the variable show as a color in the editor.
float cutoff;
PROPERTIES_END //macro: };
```

## Material semantics
By adding a semantic to a variable it's possible to customize how it will be viewed in the editor. The following semantics are available:
* COLOR

## Textures
Textures are defined the same way as they are in regular HLSL. A sampler does not need to be defined if a sampler state group is used.

# Effect state groups
States that are usually bound by the code can be defined directly in the shader. These states are:
* Blend State
* Depth and Stencil State
* Rasterizer State
* Sampler State

These states will be ignored if they are bound by the code.
Click [here](https://msdn.microsoft.com/en-us/library/windows/desktop/ff476121(v=vs.85).aspx) for more information about state groups.

## Shader pass
A shader pass is defined inside a technique and is essentially the instructions for what the shader will do. Here you define what shaders to use for each step and what state groups to use. See example below for more information.

## Limitations
Currently, Thomas only supports the use of one technique per effect file but can contain multiple passes that can be toggled on or off from material instances. Adding [annotations](https://msdn.microsoft.com/en-us/library/windows/desktop/ff476117(v=vs.85).aspx) to global variables currently does nothing. But in the future, this should be a way to set the default value of a variable.

## Example effect
```hlsl

#include <ThomasCG.hlsl>
Texture2D ambientTex;

SamplerState StandardWrapSampler
{
    Filter = MIN_MAG_MIP_LINEAR;
    AddressU = Wrap;
    AddressV = Wrap;
};

cbuffer MATERIAL_PROPERTIES
{
	float4 matColor : COLOR; //Color semantic to tell the editor that it's a color
};


DepthStencilState EnableDepth
{
	DepthEnable = TRUE;
	DepthWriteMask = ALL;
	DepthFunc = LESS_EQUAL;
};

RasterizerState TestRasterizer
{
	FillMode = SOLID;
	CullMode = BACK;
	FrontCounterClockWise = TRUE;
	DepthClipEnable = FALSE;
};


BlendState AlphaBlendingOn
{
	BlendEnable[0] = TRUE;
	SrcBlend = SRC_ALPHA;
	DestBlend = INV_SRC_ALPHA;
	BlendOp = ADD;
	SrcBlendAlpha = ZERO;
	DestBlendAlpha = ZERO;
	BlendOpAlpha = ADD;
	RenderTargetWriteMask[0] = 0x0F;

};

struct v2f 
{
	float4 vertex : SV_POSITION;
        float2 texcoord : TEXCOORD0;
};

v2f vert(appdata_thomas v) //appdata_thomas defined in ThomasCG.hlsl
{
	v2f o;
	o.vertex = ThomasObjectToClipPos(v.vertex); //helper function from ThomasCG.hlsl
        o.texcoord = v.texcoord;
	return o;
}


float4 frag(v2f input) : SV_TARGET
{
    return ambientTex.Sample(StandardWrapSampler, input.texcoord) * matColor;
}


technique11 Standard {
	pass P0 {
		VERT(vert()); //helper macro from ThomasCG.hlsl
		SetGeometryShader(NULL);
		FRAG(frag());
		SetDepthStencilState(EnableDepth, 0);
		SetRasterizerState(TestRasterizer);
		SetBlendState(AlphaBlendingOn, float4(0.0f, 0.0f, 0.0f, 0.0f), 0xFFFFFFFF);
	}

}
```

