import os
from typing import Optional
from fastapi import FastAPI, HTTPException, Query
from fastapi.middleware.cors import CORSMiddleware
from pydantic import BaseModel
from sqlalchemy import create_engine, Column, Integer, String, Float, Boolean, Text
from sqlalchemy.orm import declarative_base, sessionmaker

DATABASE_URL = os.getenv("DATABASE_URL")
if DATABASE_URL and DATABASE_URL.startswith("postgres://"):
    DATABASE_URL = DATABASE_URL.replace("postgres://", "postgresql://", 1)

if not DATABASE_URL:
    raise RuntimeError("Не задана переменная окружения DATABASE_URL")

engine = create_engine(DATABASE_URL, pool_pre_ping=True)
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)
Base = declarative_base()


class Property(Base):
    __tablename__ = "properties"

    id = Column(Integer, primary_key=True, index=True)
    title = Column(String, nullable=False)
    description = Column(Text, nullable=True)
    price = Column(Float, nullable=False)
    city = Column(String, default="Грозный")
    district = Column(String, nullable=True)
    property_type = Column(String, nullable=False)  # новостройка, вторичка, дом, участок
    rooms = Column(Integer, nullable=True)
    area = Column(Float, nullable=True)
    has_zelenka = Column(Boolean, default=False)
    islamic_installment = Column(Boolean, default=False)
    seller_type = Column(String, default="собственник")  # застройщик, агентство, собственник
    contact_phone = Column(String, nullable=False)


Base.metadata.create_all(bind=engine)

app = FastAPI(title="Darvan API", version="1.0.0")

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)


class PropertyCreate(BaseModel):
    title: str
    description: Optional[str] = None
    price: float
    city: str = "Грозный"
    district: Optional[str] = None
    property_type: str
    rooms: Optional[int] = None
    area: Optional[float] = None
    has_zelenka: bool = False
    islamic_installment: bool = False
    seller_type: str = "собственник"
    contact_phone: str


@app.get("/")
def root():
    return {"status": "ok", "service": "Darvan Real Estate API"}


@app.get("/api/properties")
def get_properties(
    city: Optional[str] = None,
    property_type: Optional[str] = None,
    has_zelenka: Optional[bool] = None,
    islamic_installment: Optional[bool] = None,
    max_price: Optional[float] = Query(default=None),
):
    db = SessionLocal()
    try:
        query = db.query(Property)
        if city:
            query = query.filter(Property.city == city)
        if property_type:
            query = query.filter(Property.property_type == property_type)
        if has_zelenka is not None:
            query = query.filter(Property.has_zelenka == has_zelenka)
        if islamic_installment is not None:
            query = query.filter(Property.islamic_installment == islamic_installment)
        if max_price is not None:
            query = query.filter(Property.price <= max_price)
        return query.order_by(Property.id.desc()).all()
    finally:
        db.close()


@app.post("/api/properties")
def create_property(item: PropertyCreate):
    db = SessionLocal()
    try:
        new_prop = Property(**item.model_dump())
        db.add(new_prop)
        db.commit()
        db.refresh(new_prop)
        return new_prop
    finally:
        db.close()


@app.get("/api/properties/{property_id}")
def get_property(property_id: int):
    db = SessionLocal()
    try:
        prop = db.query(Property).filter(Property.id == property_id).first()
        if not prop:
            raise HTTPException(status_code=404, detail="Объект не найден")
        return prop
    finally:
        db.close()
