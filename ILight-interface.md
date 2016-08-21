The light hierarchy is broken into general, ILight and progresses into more specific light types; ILightDirection, ILightPoint and ILightSpot.  ILight holds the most common of functions; GetColor/SetColor.  Since not all lights have the same properties, a GetDirection set in the base ILight interface wouldn't make sense.

Directional lights include infinite lights and spot lights.  As such ILightSpot inherits from ILightDirection.  
Point lights include candles, lamps, etc.  The have position, but shine light in all directions, so they would inherit from ILightPoint.  Spot lights also have a position, so they inherit from ILightPoint as well.

Since these are just interfaces, concrete classes will have to derive from them adding their own members and defining the pure virtual functions of the interfaces.  Because of vtables created with inheritance, a separate struct will have to be made that hold just the data (the position, color and direction, etc).  The easiest way to handle this would be to create an object of the struct and store it as the member of the concrete light class.

Example:
     
     struct LightInfiniteData
     {
          float m_color[4];
          float m_direction[3];
          float m_intensity;  // could be just padding if not used.
     };
     
     class Light_Infinite :public ILightDirection
     {
     public:
          Light_Infinite() = default;
          // implement inherited virtual functions
          // ...
          LightInfiniteData GetData()const;
     private:
          LightInfiniteData m_data;
     };
