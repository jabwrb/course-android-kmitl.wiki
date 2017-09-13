### Intent
* Implicit intent: รูปแบบการใช้งาน Intent ที่มีการระบุ Component ปลายทางอย่างเจาะจง
* Explicit intent: รูปแบบการใช้งาน Intent ที่ไม่ได้ระบุ Component อย่างเจาะจง แต่จะมีการกำหนดเงื่อนไข (Action, Type, Category)
และ Android system จะดูว่ามีตัวไหนที่รองรับบ้าง แล้วให้ user เลือก

### การส่ง Object ผ่าน Extra
* Serializable: interface ของ Java เลย implement มาใช้ได้
* Parcelable: interface ของ Android ไม่มีการใช้ reflection ประสิทธิภาพจึงดีกว่า Serializable