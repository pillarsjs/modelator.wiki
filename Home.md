#¿Qué es Modelator?
Es una librería que, mediante la definición de un esquema, p.e.:
`const insertData = {
  textI18n : {
    en : 'Hello new!',
    es : 'Hola nuevo!'
  },
  text : 'Texto!',
  garbage : '%%%%%',
  list : [
    {
      img: "/to.mod.file",
      sublist : [
        {
          chk : 1
        },
        {
          chk : false
        }
      ]
    },
    {
      // _id : 0,
      img : "/to.new.file",
      text : 'newText'
    }
  ],
  subset : {
    subsetA : "ModSubset"
  }
};`