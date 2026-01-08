"use client"

import { useState, useEffect } from "react"
import {
  LineChart,
  Line,
  XAxis,
  YAxis,
  CartesianGrid,
  Tooltip,
  Legend,
  ResponsiveContainer,
  ReferenceLine,
} from "recharts"
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card"
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from "@/components/ui/select"
import { Input } from "@/components/ui/input"
import { Label } from "@/components/ui/label"
import { Button } from "@/components/ui/button"
import { Settings } from "lucide-react"
import { Textarea } from "@/components/ui/textarea"
import { createClient } from "@/lib/supabase/client"
;<style jsx global>{`
  /* Hide number input arrows */
  input[type="number"]::-webkit-outer-spin-button,
  input[type="number"]::-webkit-inner-spin-button {
    -webkit-appearance: none;
    margin: 0;
  }
  input[type="number"] {
    -moz-appearance: textfield;
  }
`}</style>

const initialMealCostData = [
  { week: "W2", date: "2-Sep", fy26: 3.67, fy25: 3.21 },
  { week: "W3", date: "9-Sep", fy26: 3.73, fy25: 3.58 },
  { week: "W4", date: "16-Sep", fy26: 3.81, fy25: 3.92 },
  { week: "W5", date: "23-Sep", fy26: 3.92, fy25: 3.74 },
  { week: "W6", date: "30-Sep", fy26: 3.96, fy25: 4.21 },
  { week: "W7", date: "7-Oct", fy26: 4.04, fy25: 3.89 },
  { week: "W8", date: "14-Oct", fy26: 4.6, fy25: 4.46 },
  { week: "W9", date: "21-Oct", fy26: 3.87, fy25: 3.75 },
  { week: "W10", date: "28-Oct", fy26: 3.87, fy25: 3.82 },
  { week: "W11", date: "4-Nov", fy26: 4.77, fy25: 5.23 },
  { week: "W12", date: "11-Nov", fy26: 4.0, fy25: 4.04 },
]

const initialMealsServedData = [
  { week: "W2", date: "2-Sep", fy26: 192620, fy25: 193364 },
  { week: "W3", date: "9-Sep", fy26: 225724, fy25: 222858 },
  { week: "W4", date: "16-Sep", fy26: 218689, fy25: 215789 },
  { week: "W5", date: "23-Sep", fy26: 217699, fy25: 214824 },
  { week: "W6", date: "30-Sep", fy26: 214153, fy25: 209435 },
  { week: "W7", date: "7-Oct", fy26: 220553, fy25: 213743 },
  { week: "W8", date: "14-Oct", fy26: 166643, fy25: 165852 },
  { week: "W9", date: "21-Oct", fy26: 216179, fy25: 208696 },
  { week: "W10", date: "28-Oct", fy26: 207515, fy25: 208417 },
  { week: "W11", date: "4-Nov", fy26: 203003, fy25: 202022 },
  { week: "W12", date: "11-Nov", fy26: 192999, fy25: 179240 },
]

const initialFoodUsageData = [
  { week: "W2", date: "2-Sep", fy26: 706513, fy25: 620386 },
  { week: "W3", date: "9-Sep", fy26: 841570, fy25: 798901 },
  { week: "W4", date: "16-Sep", fy26: 832574, fy25: 845323 },
  { week: "W5", date: "23-Sep", fy26: 852679, fy25: 802545 },
  { week: "W6", date: "30-Sep", fy26: 849036, fy25: 881347 },
  { week: "W7", date: "7-Oct", fy26: 891915, fy25: 831020 },
  { week: "W8", date: "14-Oct", fy26: 766200, fy25: 739890 },
  { week: "W9", date: "21-Oct", fy26: 836884, fy25: 782942 },
  { week: "W10", date: "28-Oct", fy26: 803742, fy25: 796199 },
  { week: "W11", date: "4-Nov", fy26: 968947, fy25: 1057203 },
  { week: "W12", date: "11-Nov", fy26: 772564, fy25: 723699 },
]

const initialAmbassadorsFeedbackData = [
  { location: "Worcester Commons", taste: 8.5, cleanliness: 8, staff: 8, average: 8.17 },
  { location: "Franklin Dining Commons", taste: 7.5, cleanliness: 8, staff: 7.5, average: 7.67 },
  { location: "Hampshire Dining Commons", taste: 9, cleanliness: 8, staff: 8.5, average: 8.5 },
  { location: "Berkshire Dining Commons", taste: 8, cleanliness: 8, staff: 8, average: 8.0 },
  { location: "Mullins / Other Retail", taste: 7, cleanliness: 7.5, staff: 7.5, average: 7.33 },
  { location: "Bluewall / Harvest", taste: 8, cleanliness: 7.5, staff: 8, average: 7.83 },
]

interface TooltipPayloadItem {
  value: number
  dataKey: string
  color: string
  name: string
}

interface CustomTooltipProps {
  active?: boolean
  payload?: TooltipPayloadItem[]
}

const CustomTooltip = ({ active, payload }: CustomTooltipProps) => {
  if (active && payload && payload.length) {
    return (
      <div className="bg-white border border-slate-200 rounded-md shadow-md p-3">
        {payload.map((entry, index) => {
          let displayValue: string | number = entry.value
          if (entry.dataKey.includes("fy") && entry.value > 1000) {
            displayValue = `${(entry.value / 1000).toFixed(1)}k`
          } else if (entry.dataKey.includes("fy") && entry.value < 10) {
            displayValue = `$${entry.value.toFixed(2)}`
          }
          return (
            <p key={index} style={{ color: entry.color }} className="text-sm font-medium">
              {entry.name}: {displayValue}
            </p>
          )
        })}
      </div>
    )
  }
  return null
}

interface LegendPayloadItem {
  color: string
  value: string
}

interface CustomLegendProps {
  payload?: LegendPayloadItem[]
}

const CustomLegend = ({ payload }: CustomLegendProps) => {
  return (
    <div className="flex items-center justify-center gap-6 pt-4">
      {payload?.map((entry, index) => {
        const isFirst = index === 0
        return (
          <div key={`legend-${index}`} className="flex items-center gap-2">
            {isFirst ? (
              <svg width="12" height="12" viewBox="0 0 12 12">
                <circle cx="6" cy="6" r="5" fill={entry.color} />
              </svg>
            ) : (
              <svg width="12" height="12" viewBox="0 0 12 12">
                <rect x="1" y="1" width="10" height="10" fill={entry.color} />
              </svg>
            )}
            <span className="text-sm text-slate-600">{entry.value}</span>
          </div>
        )
      })}
    </div>
  )
}

// Changed Dashboard to DashboardPage
export default function DashboardPage() {
  const [editorVisible, setEditorVisible] = useState(false)
  const [isLoading, setIsLoading] = useState(true)
  const [isSaving, setIsSaving] = useState(false)
  const [saveMessage, setSaveMessage] = useState<string | null>(null)

  const [selectedWeek, setSelectedWeek] = useState(12)
  const [currentWeek, setCurrentWeek] = useState(12)

  const [weeklyMealCost, setWeeklyMealCost] = useState(4.0)
  const [weeklyMealsServed, setWeeklyMealsServed] = useState(192999)
  const [weeklyFoodWaste, setWeeklyFoodWaste] = useState(9267)
  const [ambassadorOverallScore, setAmbassadorOverallScore] = useState<number>(7.9)
  const [ambassadorSat, setAmbassadorSat] = useState<number>(7.9)
  const [totalFoodProduction, setTotalFoodProduction] = useState(289543)
  const [weeklyFoodUsage, setWeeklyFoodUsage] = useState(772564)

  const [mealCost, setMealCost] = useState({
    Worcester: 3.67,
    Franklin: 3.73,
    Hampshire: 3.81,
    Berkshire: 3.92,
  })

  const [perPlateCosts, setPerPlateCosts] = useState({
    Worcester: 3.78,
    Franklin: 4.3,
    Hampshire: 4.02,
    Berkshire: 4.05,
  })

  const [ambassadorScores, setAmbassadorScores] = useState(initialAmbassadorsFeedbackData)
  const [editingLocation, setEditingLocation] = useState("Worcester Commons")

  const [locationComments, setLocationComments] = useState<Record<string, { positive: string[]; negative: string[] }>>({
    "Worcester Commons": { positive: ["", "", ""], negative: ["", "", ""] },
    "Franklin Dining Commons": { positive: ["", "", ""], negative: ["", "", ""] },
    "Hampshire Dining Commons": { positive: ["", "", ""], negative: ["", "", ""] },
    "Berkshire Dining Commons": { positive: ["", "", ""], negative: ["", "", ""] },
    "Bluewall / Harvest": { positive: ["", "", ""], negative: ["", "", ""] },
    "Mullins / Other Retail": { positive: ["", "", ""], negative: ["", "", ""] },
  })

  const [mealCostData, setMealCostData] = useState(initialMealCostData)
  const [mealsServedData, setMealsServedData] = useState(initialMealsServedData)
  const [foodUsageData, setFoodUsageData] = useState(initialFoodUsageData)

  const [selectedLocation, setSelectedLocation] = useState<string>("overall")
  const [selectedTextTellLocation, setSelectedTextTellLocation] = useState<string>("Overall")

  const [draftSelectedWeek, setDraftSelectedWeek] = useState(12)
  const [draftCurrentWeek, setDraftCurrentWeek] = useState(12)
  const [draftWeeklyMealCost, setDraftWeeklyMealCost] = useState(4.0)
  const [draftWeeklyMealsServed, setDraftWeeklyMealsServed] = useState(192999)
  const [draftWeeklyFoodWaste, setDraftWeeklyFoodWaste] = useState(9267)
  const [draftAmbassadorOverallScore, setDraftAmbassadorOverallScore] = useState<number>(7.9)
  const [draftAmbassadorSat, setDraftAmbassadorSat] = useState<number>(7.9) // Added draftAmbassadorSat
  const [draftTotalFoodProduction, setDraftTotalFoodProduction] = useState(289543)
  const [draftWeeklyFoodUsage, setDraftWeeklyFoodUsage] = useState(772564)

  const [draftFY25MealsServed, setDraftFY25MealsServed] = useState(179240)
  const [draftFY25FoodUsage, setDraftFY25FoodUsage] = useState(723699)
  const [draftFY25MealCost, setDraftFY25MealCost] = useState(4.04)

  const [draftPerPlateCosts, setDraftPerPlateCosts] = useState({
    Worcester: 3.78,
    Franklin: 4.3,
    Hampshire: 4.02,
    Berkshire: 4.05,
  })
  const [draftAmbassadorScores, setDraftAmbassadorScores] = useState(initialAmbassadorsFeedbackData)
  const [draftLocationComments, setDraftLocationComments] = useState<
    Record<string, { positive: string[]; negative: string[] }>
  >({
    "Worcester Commons": { positive: ["", "", ""], negative: ["", "", ""] },
    "Franklin Dining Commons": { positive: ["", "", ""], negative: ["", "", ""] },
    "Hampshire Dining Commons": { positive: ["", "", ""], negative: ["", "", ""] },
    "Berkshire Dining Commons": { positive: ["", "", ""], negative: ["", "", ""] },
    "Bluewall / Harvest": { positive: ["", "", ""], negative: ["", "", ""] },
    "Mullins / Other Retail": { positive: ["", "", ""], negative: ["", "", ""] },
  })

  const [isDataLoaded, setIsDataLoaded] = useState(false)

  useEffect(() => {
    const loadDataFromSupabase = async () => {
      setIsLoading(true)
      try {
        const supabase = createClient()

        const { data, error } = await supabase
          .from("weekly_metrics")
          .select("*")
          .order("week_number", { ascending: true })

        if (error) {
          console.error("Error loading data from Supabase:", error)
          setIsDataLoaded(true)
          setIsLoading(false)
          return
        }

        if (data && data.length > 0) {
          const filteredData = data.filter((row) => row.week_number !== 1)

          const mealCost = filteredData.map((row) => ({
            week: row.week_label,
            date: getDateForWeek(row.week_number),
            fy26: Number(row.fcpm),
            fy25: Number(row.fy25_fcpm),
          }))

          const mealsServed = filteredData.map((row) => ({
            week: row.week_label,
            date: getDateForWeek(row.week_number),
            fy26: row.meals_served,
            fy25: row.fy25_meals_served,
          }))

          const foodUsage = filteredData.map((row) => ({
            week: row.week_label,
            date: getDateForWeek(row.week_number),
            fy26: Number(row.food_usage),
            fy25: Number(row.fy25_food_usage),
          }))

          setMealCostData(mealCost)
          setMealsServedData(mealsServed)
          setFoodUsageData(foodUsage)

          const lastWeek = data[data.length - 1]
          if (lastWeek) {
            setCurrentWeek(lastWeek.week_number)
            setSelectedWeek(lastWeek.week_number)
            setDraftCurrentWeek(lastWeek.week_number)
            setDraftSelectedWeek(lastWeek.week_number)
          }
        }
      } catch (error) {
        console.error("Error loading data from Supabase:", error)
      }
      setIsDataLoaded(true)
      setIsLoading(false)
    }

    loadDataFromSupabase()
  }, [])

  const getDateForWeek = (weekNum: number): string => {
    const baseDates: Record<number, string> = {
      2: "2-Sep",
      3: "9-Sep",
      4: "16-Sep",
      5: "23-Sep",
      6: "30-Sep",
      7: "7-Oct",
      8: "14-Oct",
      9: "21-Oct",
      10: "28-Oct",
      11: "4-Nov",
      12: "11-Nov",
      13: "18-Nov",
      14: "25-Nov",
      15: "2-Dec",
      16: "9-Dec",
      17: "16-Dec",
      18: "23-Dec",
      19: "30-Dec",
      20: "6-Jan",
      21: "13-Jan",
    }
    return baseDates[weekNum] || `W${weekNum}`
  }

  const getWeekNumber = (weekLabel: string): number => {
    const match = weekLabel.match(/W(\d+)/)
    return match ? Number.parseInt(match[1], 10) : 0
  }

  const sortByWeek = <T extends { week: string }>(data: T[]): T[] => {
    return [...data].sort((a, b) => getWeekNumber(a.week) - getWeekNumber(b.week))
  }

  const loadWeekData = async (weekNum: number) => {
    try {
      const supabase = createClient()
      const { data, error } = await supabase.from("weekly_metrics").select("*").eq("week_number", weekNum).single()

      if (!error && data) {
        // Update live state
        setCurrentWeek(weekNum)
        setWeeklyMealCost(Number(data.fcpm) || 0)
        setWeeklyMealsServed(data.meals_served || 0)
        setWeeklyFoodUsage(Number(data.food_usage) || 0)
        setWeeklyFoodWaste(Number(data.food_waste) || 0)
        setTotalFoodProduction(Number(data.food_produced) || 0)
        setAmbassadorOverallScore(Number(data.ambassador_overall_score) || 7.9)
        setAmbassadorSat(Number(data.ambassador_overall_score) || 7.9)

        // Update draft state
        setDraftCurrentWeek(weekNum)
        setDraftSelectedWeek(weekNum)
        setDraftWeeklyMealCost(Number(data.fcpm) || 0)
        setDraftWeeklyMealsServed(data.meals_served || 0)
        setDraftWeeklyFoodUsage(Number(data.food_usage) || 0)
        setDraftWeeklyFoodWaste(data.food_waste || 0)
        setDraftTotalFoodProduction(Number(data.food_produced) || 0)
        setDraftAmbassadorSat(Number(data.ambassador_overall_score) || 7.9)
        setDraftAmbassadorOverallScore(Number(data.ambassador_overall_score) || 7.9)

        setDraftFY25MealsServed(data.fy25_meals_served || 0)
        setDraftFY25FoodUsage(Number(data.fy25_food_usage) || 0)
        setDraftFY25MealCost(Number(data.fy25_fcpm) || 0)

        if (data.per_plate_cost_worcester !== undefined) {
          const loadedPerPlateCosts = {
            Worcester: Number(data.per_plate_cost_worcester) || 0,
            Franklin: Number(data.per_plate_cost_franklin) || 0,
            Hampshire: Number(data.per_plate_cost_hampshire) || 0,
            Berkshire: Number(data.per_plate_cost_berkshire) || 0,
          }
          setPerPlateCosts(loadedPerPlateCosts)
          setDraftPerPlateCosts(loadedPerPlateCosts)
        }

        // Load ambassador scores from DB
        if (data.ambassador_taste && data.ambassador_cleanliness && data.ambassador_friendliness) {
          const loadedScores = initialAmbassadorsFeedbackData.map((score) => {
            const taste = data.ambassador_taste?.[score.location] ?? score.taste
            const cleanliness = data.ambassador_cleanliness?.[score.location] ?? score.cleanliness
            const staff = data.ambassador_friendliness?.[score.location] ?? score.staff
            const average = (taste + cleanliness + staff) / 3
            return {
              location: score.location,
              taste,
              cleanliness,
              staff,
              average: Number(average.toFixed(2)),
            }
          })
          setAmbassadorScores(loadedScores)
          setDraftAmbassadorScores(loadedScores)
        } else {
          setAmbassadorScores(initialAmbassadorsFeedbackData)
          setDraftAmbassadorScores(initialAmbassadorsFeedbackData)
          setAmbassadorOverallScore(7.9)
          setDraftAmbassadorOverallScore(7.9)
          setAmbassadorSat(7.9)
          setDraftAmbassadorSat(7.9)
        }

        if (data.text_tell_comments && Object.keys(data.text_tell_comments).length > 0) {
          setLocationComments(data.text_tell_comments)
          setDraftLocationComments(data.text_tell_comments)
        } else {
          // Empty structure when no data exists
          const emptyComments = {
            "Worcester Commons": { positive: [], negative: [] },
            "Franklin Dining Commons": { positive: [], negative: [] },
            "Hampshire Dining Commons": { positive: [], negative: [] },
            "Berkshire Dining Commons": { positive: [], negative: [] },
            "Bluewall / Harvest": { positive: [], negative: [] },
            "Mullins / Other Retail": { positive: [], negative: [] },
          }
          setLocationComments(emptyComments)
          setDraftLocationComments(emptyComments)
        }
      }
    } catch (error) {
      console.error("Error loading week data:", error)
    }
  }

  useEffect(() => {
    if (isDataLoaded && selectedWeek) {
      loadWeekData(selectedWeek)
    }
  }, [selectedWeek, isDataLoaded])

  // This function is now redundant due to the above useEffect and updateWeekDataFromSupabase
  // const updateWeekData = () => {
  //   const weekKey = `W${currentWeek}`

  //   setMealCostData((prev) => prev.map((item) => (item.week === weekKey ? { ...item, fy26: weeklyMealCost } : item)))

  //   setMealsServedData((prev) =>
  //     prev.map((item) => (item.week === weekKey ? { ...item, fy26: weeklyMealsServed } : item)),
  //   )

  //   setFoodUsageData((prev) => prev.map((item) => (item.week === weekKey ? { ...item, fy26: weeklyFoodUsage } : item)))
  // }

  const applyChanges = async () => {
    setIsSaving(true)
    setSaveMessage(null)

    try {
      setSelectedWeek(draftCurrentWeek)
      setCurrentWeek(draftCurrentWeek)
      setWeeklyMealCost(draftWeeklyMealCost)
      setWeeklyMealsServed(draftWeeklyMealsServed)
      setWeeklyFoodWaste(draftWeeklyFoodWaste)
      setAmbassadorSat(draftAmbassadorSat) // Fixed: Use setAmbassadorSat
      setTotalFoodProduction(draftTotalFoodProduction)
      setWeeklyFoodUsage(draftWeeklyFoodUsage)
      setPerPlateCosts(draftPerPlateCosts)
      setAmbassadorScores(draftAmbassadorScores)
      setLocationComments(draftLocationComments)

      const computedOverallScore =
        draftAmbassadorScores.reduce((sum, item) => sum + item.average, 0) / draftAmbassadorScores.length
      setAmbassadorOverallScore(computedOverallScore)
      setDraftAmbassadorOverallScore(computedOverallScore) // Also update draft state for consistency
      setAmbassadorSat(computedOverallScore)
      setDraftAmbassadorSat(computedOverallScore)

      const weekNum = draftCurrentWeek
      const weekLabel = `W${weekNum}`
      const dateLabel = getDateForWeek(weekNum)

      const updatedMealCostData = [...mealCostData]
      const mealCostIndex = updatedMealCostData.findIndex((d) => d.week === weekLabel)
      if (mealCostIndex !== -1) {
        updatedMealCostData[mealCostIndex] = {
          ...updatedMealCostData[mealCostIndex],
          fy26: draftWeeklyMealCost,
          fy25: draftFY25MealCost,
        }
      } else {
        updatedMealCostData.push({
          week: weekLabel,
          date: dateLabel,
          fy26: draftWeeklyMealCost,
          fy25: draftFY25MealCost,
        })
      }
      const sortedMealCost = sortByWeek(updatedMealCostData).filter((d) => getWeekNumber(d.week) !== 1)
      setMealCostData(sortedMealCost)

      const updatedMealsServedData = [...mealsServedData]
      const mealsIndex = updatedMealsServedData.findIndex((d) => d.week === weekLabel)
      if (mealsIndex !== -1) {
        updatedMealsServedData[mealsIndex] = {
          ...updatedMealsServedData[mealsIndex],
          fy26: draftWeeklyMealsServed,
          fy25: draftFY25MealsServed,
        }
      } else {
        updatedMealsServedData.push({
          week: weekLabel,
          date: dateLabel,
          fy26: draftWeeklyMealsServed,
          fy25: draftFY25MealsServed,
        })
      }
      const sortedMealsServed = sortByWeek(updatedMealsServedData).filter((d) => getWeekNumber(d.week) !== 1)
      setMealsServedData(sortedMealsServed)

      const updatedFoodUsageData = [...foodUsageData]
      const foodUsageIndex = updatedFoodUsageData.findIndex((d) => d.week === weekLabel)
      if (foodUsageIndex !== -1) {
        updatedFoodUsageData[foodUsageIndex] = {
          ...updatedFoodUsageData[foodUsageIndex],
          fy26: draftWeeklyFoodUsage,
          fy25: draftFY25FoodUsage,
        }
      } else {
        updatedFoodUsageData.push({
          week: weekLabel,
          date: dateLabel,
          fy26: draftWeeklyFoodUsage,
          fy25: draftFY25FoodUsage,
        })
      }
      const sortedFoodUsage = sortByWeek(updatedFoodUsageData).filter((d) => getWeekNumber(d.week) !== 1)
      setFoodUsageData(sortedFoodUsage)

      const ambassadorTaste: Record<string, number> = {}
      const ambassadorCleanliness: Record<string, number> = {}
      const ambassadorFriendliness: Record<string, number> = {}

      draftAmbassadorScores.forEach((score) => {
        ambassadorTaste[score.location] = score.taste
        ambassadorCleanliness[score.location] = score.cleanliness
        ambassadorFriendliness[score.location] = score.staff
      })

      const supabase = createClient()
      const { error } = await supabase.from("weekly_metrics").upsert(
        {
          week_number: weekNum,
          week_label: weekLabel,
          meals_served: draftWeeklyMealsServed,
          food_usage: draftWeeklyFoodUsage,
          food_waste: draftWeeklyFoodWaste,
          food_produced: draftTotalFoodProduction,
          fcpm: draftWeeklyMealCost,
          fy25_meals_served: draftFY25MealsServed,
          fy25_food_usage: draftFY25FoodUsage,
          fy25_fcpm: draftFY25MealCost,
          ambassador_taste: ambassadorTaste,
          ambassador_cleanliness: ambassadorCleanliness,
          ambassador_friendliness: ambassadorFriendliness,
          ambassador_overall_score: computedOverallScore, // Use the computed score
          text_tell_comments: draftLocationComments,
          per_plate_cost_worcester: draftPerPlateCosts.Worcester,
          per_plate_cost_franklin: draftPerPlateCosts.Franklin,
          per_plate_cost_hampshire: draftPerPlateCosts.Hampshire,
          per_plate_cost_berkshire: draftPerPlateCosts.Berkshire,
        },
        { onConflict: "week_number" },
      )

      if (error) {
        console.error("Error saving to database:", error)
        setSaveMessage("Error saving data")
      } else {
        setSaveMessage(`Week ${weekNum} updated successfully!`)
      }
    } catch (error) {
      console.error("Error updating dashboard:", error)
      setSaveMessage("Error updating dashboard")
    } finally {
      setIsSaving(false)
      setTimeout(() => setSaveMessage(null), 3000)
    }
  }

  const discardChanges = () => {
    // Revert all draft states to their current live states
    setDraftSelectedWeek(selectedWeek)
    setDraftCurrentWeek(currentWeek)
    setDraftWeeklyMealCost(weeklyMealCost)
    setDraftWeeklyMealsServed(weeklyMealsServed)
    setDraftWeeklyFoodWaste(weeklyFoodWaste)
    setDraftAmbassadorSat(ambassadorOverallScore) // Fixed: Use ambassadorOverallScore
    setDraftTotalFoodProduction(totalFoodProduction)
    setDraftWeeklyFoodUsage(weeklyFoodUsage)
    setDraftPerPlateCosts(perPlateCosts)
    setDraftAmbassadorScores(ambassadorScores)
    setDraftLocationComments(locationComments)
    setDraftAmbassadorOverallScore(ambassadorOverallScore)
    // The following lines might be problematic if currentWeek is not in initial data
    setDraftFY25MealsServed(initialMealsServedData.find((d) => d.week === `W${currentWeek}`)?.fy25 ?? 0)
    setDraftFY25FoodUsage(initialFoodUsageData.find((d) => d.week === `W${currentWeek}`)?.fy25 ?? 0)
    setDraftFY25MealCost(initialMealCostData.find((d) => d.week === `W${currentWeek}`)?.fy25 ?? 0)
  }

  const updateWeekDataFromSupabase = async () => {
    await loadWeekData(currentWeek)
  }

  const generateOverallInsights = () => {
    const allPositive: string[] = []
    const allNegative: string[] = []

    Object.values(locationComments).forEach((comments) => {
      comments.positive.forEach((c) => c.trim() && allPositive.push(c.trim()))
      comments.negative.forEach((c) => c.trim() && allNegative.push(c.trim()))
    })

    // Analyze positive comments and generate summary highlights
    const generatePositiveSummaries = (comments: string[]): string[] => {
      const themes = {
        food_quality: [] as string[],
        variety: [] as string[],
        ambiance: [] as string[],
        requests: [] as string[],
      }

      comments.forEach((comment) => {
        const lower = comment.toLowerCase()
        if (
          lower.includes("soup") ||
          lower.includes("daal") ||
          lower.includes("dim sum") ||
          lower.includes("hummus") ||
          lower.includes("brownie") ||
          lower.includes("tiramisu") ||
          lower.includes("momos")
        ) {
          themes.food_quality.push(comment)
        }
        if (lower.includes("music") || lower.includes("jazz") || lower.includes("ambiance")) {
          themes.ambiance.push(comment)
        }
        if (lower.includes("please") || lower.includes("bring back") || lower.includes("need")) {
          themes.requests.push(comment)
        }
      })

      const summaries: string[] = []

      if (themes.food_quality.length > 0) {
        summaries.push(
          "Students highly appreciate specialty dishes and homemade items, particularly ethnic cuisines and baked goods across all locations.",
        )
      }
      if (themes.ambiance.length > 0) {
        summaries.push(
          "Dining atmosphere enhancements like music and ambiance are well-received and encouraged by students.",
        )
      }
      if (summaries.length < 2 && themes.requests.length > 0) {
        summaries.push(
          "Strong student engagement with specific menu requests indicates high interest in expanding popular items.",
        )
      }
      if (summaries.length < 2) {
        summaries.push(
          "Overall positive sentiment toward food quality and dining experience across multiple locations.",
        )
      }

      return summaries.slice(0, 2)
    }

    // Analyze negative comments and generate summary improvements
    const generateNegativeSummaries = (comments: string[]): string[] => {
      const themes = {
        supplies: [] as string[],
        portions: [] as string[],
        menu_items: [] as string[],
        equipment: [] as string[],
      }

      comments.forEach((comment) => {
        const lower = comment.toLowerCase()
        if (
          lower.includes("napkin") ||
          lower.includes("ketchup") ||
          lower.includes("refill") ||
          lower.includes("silverware") ||
          lower.includes("dispenser")
        ) {
          themes.supplies.push(comment)
        }
        if (lower.includes("more") || lower.includes("ratio") || lower.includes("portion")) {
          themes.portions.push(comment)
        }
        if (lower.includes("bring back") || lower.includes("miss") || lower.includes("why don't")) {
          themes.menu_items.push(comment)
        }
        if (
          lower.includes("plastic") ||
          lower.includes("metal") ||
          lower.includes("forks") ||
          lower.includes("knives")
        ) {
          themes.equipment.push(comment)
        }
      })

      const summaries: string[] = []

      if (themes.supplies.length > 0) {
        summaries.push(
          "Supply replenishment and availability of condiments and napkins needs improvement across locations.",
        )
      }
      if (themes.portions.length > 0) {
        summaries.push("Portion sizes and food-to-accompaniment ratios should be reviewed for better balance.")
      }
      if (themes.menu_items.length > 0 && summaries.length < 2) {
        summaries.push(
          "Students request the return of previously popular menu items and more variety at certain locations.",
        )
      }
      if (themes.equipment.length > 0 && summaries.length < 2) {
        summaries.push(
          "Preference for sustainable or traditional utensils over plastic alternatives noted by students.",
        )
      }
      if (summaries.length < 2) {
        summaries.push("Continued focus on consistency and meeting student expectations across all dining facilities.")
      }

      return summaries.slice(0, 2)
    }

    return {
      highlights: generatePositiveSummaries(allPositive),
      improvements: generateNegativeSummaries(allNegative),
    }
  }

  const [overallInsights, setOverallInsights] = useState(() => generateOverallInsights())

  useEffect(() => {
    setOverallInsights(generateOverallInsights())
  }, [locationComments])

  const perPlateCostData = [
    { location: "Worcester", actual: perPlateCosts.Worcester, target: 4.09, variance: perPlateCosts.Worcester - 4.09 },
    { location: "Franklin", actual: perPlateCosts.Franklin, target: 4.09, variance: perPlateCosts.Franklin - 4.09 },
    { location: "Hampshire", actual: perPlateCosts.Hampshire, target: 4.09, variance: perPlateCosts.Hampshire - 4.09 },
    { location: "Berkshire", actual: perPlateCosts.Berkshire, target: 4.09, variance: perPlateCosts.Berkshire - 4.09 },
  ]

  const overallAverages = {
    taste: ambassadorScores.reduce((sum, item) => sum + item.taste, 0) / ambassadorScores.length,
    cleanliness: ambassadorScores.reduce((sum, item) => sum + item.cleanliness, 0) / ambassadorScores.length,
    staff: ambassadorScores.reduce((sum, item) => sum + item.staff, 0) / ambassadorScores.length,
  }

  const displayedFeedback =
    selectedLocation === "overall"
      ? {
          location: "Overall",
          taste: overallAverages.taste,
          cleanliness: overallAverages.cleanliness,
          staff: overallAverages.staff,
          average: (overallAverages.taste + overallAverages.cleanliness + overallAverages.staff) / 3,
        }
      : ambassadorScores.find((item) => item.location === selectedLocation) || ambassadorScores[0]

  const avgMealCost = (
    (perPlateCosts.Worcester + perPlateCosts.Franklin + perPlateCosts.Hampshire + perPlateCosts.Berkshire) /
    4
  ).toFixed(2)
  const ytdMealCost = (mealCostData.reduce((sum, item) => sum + item.fy26, 0) / mealCostData.length).toFixed(2)
  const week12Average = (
    perPlateCostData.reduce((sum, item) => sum + item.actual, 0) / perPlateCostData.length
  ).toFixed(2)
  const wasteRate = ((weeklyFoodWaste / totalFoodProduction) * 100).toFixed(1)

  return (
    <main className="min-h-screen bg-slate-50 p-6">
      {/* Settings Button */}
      <div className="fixed top-6 right-6 z-50">
        <Button
          onClick={() => setEditorVisible(!editorVisible)}
          variant="ghost"
          size="icon"
          className="text-slate-400 hover:text-slate-600 hover:bg-slate-100"
        >
          <Settings className="h-5 w-5" />
        </Button>
      </div>

      {/* Dashboard Editor */}
      {editorVisible && (
        <div className="fixed inset-0 bg-black/50 z-40 overflow-y-auto">
          <div className="min-h-full flex items-start justify-center p-4 pt-20">
            <div className="bg-white rounded-lg shadow-xl w-full max-w-5xl my-8 p-6">
              <h2 className="text-2xl font-bold mb-6 text-slate-900">Dashboard Editor</h2>

              <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                {/* Current Week Input */}
                <div className="space-y-4 p-4 bg-white rounded-lg border border-slate-200">
                  <h3 className="font-bold text-slate-900">Current Week</h3>

                  <div>
                    <Label htmlFor="currentWeek" className="text-sm font-medium">
                      Week Number
                    </Label>
                    <Input
                      id="currentWeek"
                      type="text"
                      inputMode="numeric"
                      value={draftCurrentWeek === 0 ? "" : String(draftCurrentWeek)}
                      onChange={(e) => {
                        const val = e.target.value
                        if (val === "") {
                          setDraftCurrentWeek(0)
                        } else {
                          const num = Number.parseInt(val)
                          if (!isNaN(num)) {
                            setDraftCurrentWeek(num)
                            setDraftSelectedWeek(num)
                          }
                        }
                      }}
                      className="mt-1"
                    />
                  </div>

                  <div>
                    <Label htmlFor="mealsServed" className="text-sm font-medium">
                      Total Meals Served
                    </Label>
                    <Input
                      id="mealsServed"
                      type="number"
                      step="0.01"
                      inputMode="decimal"
                      value={draftWeeklyMealsServed === 0 ? "" : draftWeeklyMealsServed}
                      onChange={(e) => {
                        const val = e.target.value
                        if (val === "") {
                          setDraftWeeklyMealsServed(0)
                        } else {
                          const num = Number(val)
                          if (!isNaN(num)) setDraftWeeklyMealsServed(num)
                        }
                      }}
                      className="mt-1"
                    />
                  </div>

                  <div>
                    <Label htmlFor="foodWaste" className="text-sm font-medium">
                      Food Waste (lb)
                    </Label>
                    <Input
                      id="foodWaste"
                      type="number"
                      step="0.01"
                      inputMode="decimal"
                      value={draftWeeklyFoodWaste === 0 ? "" : draftWeeklyFoodWaste}
                      onChange={(e) => {
                        const val = e.target.value
                        if (val === "") {
                          setDraftWeeklyFoodWaste(0)
                        } else {
                          const num = Number(val)
                          if (!isNaN(num)) setDraftWeeklyFoodWaste(num)
                        }
                      }}
                      className="mt-1"
                    />
                  </div>

                  <div>
                    <Label htmlFor="totalProduction" className="text-sm font-medium">
                      Total Food Production (lb)
                    </Label>
                    <Input
                      id="totalProduction"
                      type="number"
                      step="0.01"
                      inputMode="decimal"
                      value={draftTotalFoodProduction === 0 ? "" : draftTotalFoodProduction}
                      onChange={(e) => {
                        const val = e.target.value
                        if (val === "") {
                          setDraftTotalFoodProduction(0)
                        } else {
                          const num = Number(val)
                          if (!isNaN(num)) setDraftTotalFoodProduction(num)
                        }
                      }}
                      className="mt-1"
                    />
                  </div>

                  <div>
                    <Label htmlFor="weeklyMealCost" className="text-sm font-medium">
                      Weekly Meal Cost ($)
                    </Label>
                    <Input
                      id="weeklyMealCost"
                      type="number"
                      step="0.01"
                      inputMode="decimal"
                      value={draftWeeklyMealCost === 0 ? "" : draftWeeklyMealCost}
                      onChange={(e) => {
                        const val = e.target.value
                        if (val === "") {
                          setDraftWeeklyMealCost(0)
                        } else {
                          const num = Number(val)
                          if (!isNaN(num)) setDraftWeeklyMealCost(num)
                        }
                      }}
                      className="mt-1"
                    />
                  </div>

                  <div>
                    <Label htmlFor="foodUsage" className="text-sm font-medium">
                      Weekly Food Usage ($)
                    </Label>
                    <Input
                      id="foodUsage"
                      type="number"
                      step="any"
                      inputMode="decimal"
                      value={draftWeeklyFoodUsage === 0 ? "" : draftWeeklyFoodUsage}
                      onChange={(e) => {
                        const val = e.target.value
                        if (val === "") {
                          setDraftWeeklyFoodUsage(0)
                        } else {
                          const num = Number(val)
                          if (!isNaN(num)) setDraftWeeklyFoodUsage(num)
                        }
                      }}
                      className="mt-1"
                    />
                  </div>

                  <div>
                    <Label htmlFor="ambassadorSat" className="text-sm font-medium">
                      Ambassador Satisfaction
                    </Label>
                    <Input
                      id="ambassadorSat"
                      type="text"
                      inputMode="decimal"
                      value={draftAmbassadorSat === 0 ? "" : String(draftAmbassadorSat)}
                      onChange={(e) => {
                        const val = e.target.value
                        if (val === "") {
                          setDraftAmbassadorSat(0)
                        } else {
                          const num = Number.parseFloat(val)
                          if (!isNaN(num)) setDraftAmbassadorSat(num)
                        }
                      }}
                      className="mt-1"
                    />
                  </div>
                </div>

                <div className="space-y-4 p-4 bg-white rounded-lg border border-slate-200">
                  <h3 className="font-bold text-slate-900">FY25 Comparison Data</h3>

                  <div>
                    <Label htmlFor="fy25MealsServed" className="text-sm font-medium">
                      FY25 Meals Served
                    </Label>
                    <Input
                      id="fy25MealsServed"
                      type="number"
                      step="any"
                      inputMode="decimal"
                      value={draftFY25MealsServed === 0 ? "" : draftFY25MealsServed}
                      onChange={(e) => {
                        const val = e.target.value
                        if (val === "") {
                          setDraftFY25MealsServed(0)
                        } else {
                          const num = Number(val)
                          if (!isNaN(num)) setDraftFY25MealsServed(num)
                        }
                      }}
                      className="mt-1"
                    />
                  </div>

                  <div>
                    <Label htmlFor="fy25FoodUsage" className="text-sm font-medium">
                      FY25 Food Usage ($)
                    </Label>
                    <Input
                      id="fy25FoodUsage"
                      type="number"
                      step="any"
                      inputMode="decimal"
                      value={draftFY25FoodUsage === 0 ? "" : draftFY25FoodUsage}
                      onChange={(e) => {
                        const val = e.target.value
                        if (val === "") {
                          setDraftFY25FoodUsage(0)
                        } else {
                          const num = Number(val)
                          if (!isNaN(num)) setDraftFY25FoodUsage(num)
                        }
                      }}
                      className="mt-1"
                    />
                  </div>

                  <div>
                    <Label htmlFor="fy25MealCost" className="text-sm font-medium">
                      FY25 Meal Cost ($)
                    </Label>
                    <Input
                      id="fy25MealCost"
                      type="number"
                      step="any"
                      inputMode="decimal"
                      value={draftFY25MealCost === 0 ? "" : draftFY25MealCost}
                      onChange={(e) => {
                        const val = e.target.value
                        if (val === "") {
                          setDraftFY25MealCost(0)
                        } else {
                          const num = Number(val)
                          if (!isNaN(num)) setDraftFY25MealCost(num)
                        }
                      }}
                      className="mt-1"
                    />
                  </div>
                </div>

                {/* Per Plate Cost section - NO Meal Cost inputs here */}
                <div className="space-y-4 p-4 bg-white rounded-lg border border-slate-200 md:col-span-2 lg:col-span-3">
                  <h3 className="font-bold text-slate-900">Per Plate Cost</h3>

                  <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4">
                    <div>
                      <Label htmlFor="worcester" className="text-sm font-medium">
                        Worcester ($)
                      </Label>
                      <Input
                        id="worcester"
                        type="number"
                        step="any"
                        inputMode="decimal"
                        value={draftPerPlateCosts.Worcester === 0 ? "" : draftPerPlateCosts.Worcester}
                        onChange={(e) => {
                          const val = e.target.value
                          if (val === "") {
                            setDraftPerPlateCosts((prev) => ({ ...prev, Worcester: 0 }))
                          } else {
                            const num = Number(val)
                            if (!isNaN(num)) setDraftPerPlateCosts((prev) => ({ ...prev, Worcester: num }))
                          }
                        }}
                        className="mt-1"
                      />
                    </div>

                    <div>
                      <Label htmlFor="franklin" className="text-sm font-medium">
                        Franklin ($)
                      </Label>
                      <Input
                        id="franklin"
                        type="number"
                        step="any"
                        inputMode="decimal"
                        value={draftPerPlateCosts.Franklin === 0 ? "" : draftPerPlateCosts.Franklin}
                        onChange={(e) => {
                          const val = e.target.value
                          if (val === "") {
                            setDraftPerPlateCosts((prev) => ({ ...prev, Franklin: 0 }))
                          } else {
                            const num = Number(val)
                            if (!isNaN(num)) setDraftPerPlateCosts((prev) => ({ ...prev, Franklin: num }))
                          }
                        }}
                        className="mt-1"
                      />
                    </div>

                    <div>
                      <Label htmlFor="hampshire" className="text-sm font-medium">
                        Hampshire ($)
                      </Label>
                      <Input
                        id="hampshire"
                        type="number"
                        step="any"
                        inputMode="decimal"
                        value={draftPerPlateCosts.Hampshire === 0 ? "" : draftPerPlateCosts.Hampshire}
                        onChange={(e) => {
                          const val = e.target.value
                          if (val === "") {
                            setDraftPerPlateCosts((prev) => ({ ...prev, Hampshire: 0 }))
                          } else {
                            const num = Number(val)
                            if (!isNaN(num)) setDraftPerPlateCosts((prev) => ({ ...prev, Hampshire: num }))
                          }
                        }}
                        className="mt-1"
                      />
                    </div>

                    <div>
                      <Label htmlFor="berkshire" className="text-sm font-medium">
                        Berkshire ($)
                      </Label>
                      <Input
                        id="berkshire"
                        type="number"
                        step="any"
                        inputMode="decimal"
                        value={draftPerPlateCosts.Berkshire === 0 ? "" : draftPerPlateCosts.Berkshire}
                        onChange={(e) => {
                          const val = e.target.value
                          if (val === "") {
                            setDraftPerPlateCosts((prev) => ({ ...prev, Berkshire: 0 }))
                          } else {
                            const num = Number(val)
                            if (!isNaN(num)) setDraftPerPlateCosts((prev) => ({ ...prev, Berkshire: num }))
                          }
                        }}
                        className="mt-1"
                      />
                    </div>
                  </div>
                </div>

                {/* Food Production & Ambassador Feedback */}
                <div className="space-y-4 p-4 bg-white rounded-lg border border-slate-200">
                  <h3 className="font-bold text-slate-900">Production & Feedback</h3>

                  <div>
                    <Label htmlFor="production" className="text-sm font-medium">
                      Total Food Production
                    </Label>
                    <Input
                      id="production"
                      type="number"
                      step="0.01"
                      value={draftTotalFoodProduction === 0 ? "" : draftTotalFoodProduction}
                      onChange={(e) => {
                        const val = e.target.value
                        if (val === "") {
                          setDraftTotalFoodProduction(0)
                        } else {
                          const num = Number.parseFloat(val)
                          if (!isNaN(num)) setDraftTotalFoodProduction(num)
                        }
                      }}
                      className="mt-1"
                    />
                  </div>

                  <div>
                    <Label htmlFor="foodUsage" className="text-sm font-medium">
                      Weekly Food Usage ($)
                    </Label>
                    <Input
                      id="foodUsage"
                      type="number"
                      step="0.01"
                      value={draftWeeklyFoodUsage === 0 ? "" : draftWeeklyFoodUsage}
                      onChange={(e) => {
                        const val = e.target.value
                        if (val === "") {
                          setDraftWeeklyFoodUsage(0)
                        } else {
                          const num = Number.parseFloat(val)
                          if (!isNaN(num)) setDraftWeeklyFoodUsage(num)
                        }
                      }}
                      className="mt-1"
                    />
                  </div>

                  <div className="pt-2 border-t border-slate-200">
                    <Label htmlFor="locationSelect" className="text-sm font-medium">
                      Ambassador Feedback Location
                    </Label>
                    <Select value={editingLocation} onValueChange={setEditingLocation}>
                      <SelectTrigger className="mt-1">
                        <SelectValue />
                      </SelectTrigger>
                      <SelectContent>
                        {draftAmbassadorScores.map((item) => (
                          <SelectItem key={item.location} value={item.location}>
                            {item.location}
                          </SelectItem>
                        ))}
                      </SelectContent>
                    </Select>
                  </div>

                  {draftAmbassadorScores.find((s) => s.location === editingLocation) && (
                    <div className="space-y-3 pt-2">
                      <div>
                        <Label htmlFor="taste" className="text-sm font-medium">
                          Taste
                        </Label>
                        <Input
                          id="taste"
                          type="number"
                          step="any"
                          value={
                            draftAmbassadorScores.find((s) => s.location === editingLocation)?.taste === 0
                              ? ""
                              : draftAmbassadorScores.find((s) => s.location === editingLocation)?.taste
                          }
                          onChange={(e) => {
                            const val = e.target.value
                            const num = val === "" ? 0 : Number(val)
                            if (!isNaN(num)) {
                              setDraftAmbassadorScores((prev) =>
                                prev.map((item) => {
                                  if (item.location === editingLocation) {
                                    const newTaste = num
                                    const newAverage = (newTaste + item.cleanliness + item.staff) / 3
                                    return { ...item, taste: newTaste, average: newAverage }
                                  }
                                  return item
                                }),
                              )
                            }
                          }}
                          className="mt-1"
                        />
                      </div>

                      <div>
                        <Label htmlFor="cleanliness" className="text-sm font-medium">
                          Cleanliness
                        </Label>
                        <Input
                          id="cleanliness"
                          type="number"
                          step="any"
                          value={
                            draftAmbassadorScores.find((s) => s.location === editingLocation)?.cleanliness === 0
                              ? ""
                              : draftAmbassadorScores.find((s) => s.location === editingLocation)?.cleanliness
                          }
                          onChange={(e) => {
                            const val = e.target.value
                            const num = val === "" ? 0 : Number(val)
                            if (!isNaN(num)) {
                              setDraftAmbassadorScores((prev) =>
                                prev.map((item) => {
                                  if (item.location === editingLocation) {
                                    const newCleanliness = num
                                    const newAverage = (item.taste + newCleanliness + item.staff) / 3
                                    return {
                                      ...item,
                                      cleanliness: newCleanliness,
                                      average: newAverage,
                                    }
                                  }
                                  return item
                                }),
                              )
                            }
                          }}
                          className="mt-1"
                        />
                      </div>

                      <div>
                        <Label htmlFor="friendliness" className="text-sm font-medium">
                          Friendliness
                        </Label>
                        <Input
                          id="friendliness"
                          type="number"
                          step="any"
                          value={
                            draftAmbassadorScores.find((s) => s.location === editingLocation)?.staff === 0
                              ? ""
                              : draftAmbassadorScores.find((s) => s.location === editingLocation)?.staff
                          }
                          onChange={(e) => {
                            const val = e.target.value
                            const num = val === "" ? 0 : Number(val)
                            if (!isNaN(num)) {
                              setDraftAmbassadorScores((prev) =>
                                prev.map((item) => {
                                  if (item.location === editingLocation) {
                                    const newStaff = num
                                    const newAverage = (item.taste + item.cleanliness + newStaff) / 3
                                    return { ...item, staff: newStaff, average: newAverage }
                                  }
                                  return item
                                }),
                              )
                            }
                          }}
                          className="mt-1"
                        />
                      </div>
                    </div>
                  )}
                </div>
              </div>

              {/* Text n Tell Feedback */}
              <div className="p-4 bg-white rounded-lg border border-slate-200 md:col-span-2 lg:col-span-3">
                <h3 className="font-bold text-slate-900 mb-4">Text n Tell Feedback</h3>

                <div className="mb-4">
                  <Label htmlFor="commentsLocation" className="text-sm font-medium">
                    Select Location for Comments
                  </Label>
                  <Select value={editingLocation} onValueChange={setEditingLocation}>
                    <SelectTrigger className="mt-1">
                      <SelectValue />
                    </SelectTrigger>
                    <SelectContent>
                      {Object.keys(draftLocationComments).map((loc) => (
                        <SelectItem key={loc} value={loc}>
                          {loc}
                        </SelectItem>
                      ))}
                    </SelectContent>
                  </Select>
                </div>

                <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
                  <div className="space-y-3">
                    <h4 className="font-semibold text-green-700">Positive Comments</h4>
                    {[0, 1, 2].map((idx) => (
                      <div key={`pos-${idx}`}>
                        <Label className="text-xs text-slate-600">Comment {idx + 1}</Label>
                        <Textarea
                          value={draftLocationComments[editingLocation]?.positive[idx] || ""}
                          onChange={(e) => {
                            const newValue = e.target.value
                            setDraftLocationComments((prev) => ({
                              ...prev,
                              [editingLocation]: {
                                ...prev[editingLocation],
                                positive: prev[editingLocation].positive.map((c, i) => (i === idx ? newValue : c)),
                              },
                            }))
                          }}
                          placeholder={`Enter positive comment ${idx + 1}...`}
                          className="mt-1 min-h-[60px]"
                        />
                      </div>
                    ))}
                  </div>

                  <div className="space-y-3">
                    <h4 className="font-semibold text-red-700">Negative Comments</h4>
                    {[0, 1, 2].map((idx) => (
                      <div key={`neg-${idx}`}>
                        <Label className="text-xs text-slate-600">Comment {idx + 1}</Label>
                        <Textarea
                          value={draftLocationComments[editingLocation]?.negative[idx] || ""}
                          onChange={(e) => {
                            const newValue = e.target.value
                            setDraftLocationComments((prev) => ({
                              ...prev,
                              [editingLocation]: {
                                ...prev[editingLocation],
                                negative: prev[editingLocation].negative.map((c, i) => (i === idx ? newValue : c)),
                              },
                            }))
                          }}
                          placeholder={`Enter negative comment ${idx + 1}...`}
                          className="mt-1 min-h-[60px]"
                        />
                      </div>
                    ))}
                  </div>
                </div>
              </div>

              <div className="mt-6 pt-4 border-t border-slate-200 flex items-center gap-4">
                <Button
                  onClick={applyChanges}
                  disabled={isSaving}
                  className="bg-slate-700 hover:bg-slate-800 text-white"
                >
                  {isSaving ? "Saving..." : "Update Dashboard"}
                </Button>
                <Button
                  onClick={discardChanges}
                  disabled={isSaving}
                  variant="outline"
                  className="border-slate-300 hover:bg-slate-100 text-slate-700 bg-transparent"
                >
                  Discard Changes
                </Button>
                {saveMessage && <span className="text-sm text-slate-600">{saveMessage}</span>}
              </div>
            </div>

            <Button
              onClick={() => setEditorVisible(false)}
              className="mt-6 bg-slate-200 hover:bg-slate-300 text-slate-900"
            >
              Close Editor
            </Button>
          </div>
        </div>
      )}

      {/* Header */}
      <div className="mb-4">
        <div className="flex items-baseline gap-4 mb-8">
          <h1 className="text-4xl font-bold" style={{ color: "#881c1c" }}>
            UMass Dining Executive Dashboard
          </h1>
          <Select value={String(selectedWeek)} onValueChange={(val) => setSelectedWeek(Number.parseInt(val))}>
            <SelectTrigger className="w-auto border-0 bg-slate-100 text-slate-700 font-semibold text-sm px-3 py-1 rounded-md hover:bg-slate-200 focus:ring-0">
              <SelectValue>Week {selectedWeek}</SelectValue>
            </SelectTrigger>
            <SelectContent>
              <SelectItem value="11">Week 11</SelectItem>
              <SelectItem value="12">Week 12</SelectItem>
              <SelectItem value="13">Week 13</SelectItem>
              <SelectItem value="14">Week 14</SelectItem>
              <SelectItem value="15">Week 15</SelectItem>
              {(mealCostData.some((d) => d.week === "W16") ||
                mealsServedData.some((d) => d.week === "W16") ||
                foodUsageData.some((d) => d.week === "W16")) && <SelectItem value="16">Week 16</SelectItem>}
            </SelectContent>
          </Select>
        </div>
        <p className="text-base text-slate-600">Weekly Performance Analysis - FY 2026</p>
      </div>

      {/* KPI Section */}
      <section className="mb-12">
        <div className="text-sm font-semibold text-slate-700 mb-6 tracking-wide">EXECUTIVE DASHBOARD</div>
        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-5 gap-6">
          {/* Overall Satisfaction */}
          <Card className="border-2 border-slate-300 shadow-md rounded-lg">
            <CardHeader className="pb-3">
              <CardTitle className="text-sm font-medium text-slate-600 tracking-wide">OVERALL SATISFACTION</CardTitle>
            </CardHeader>
            <CardContent className="space-y-3">
              <div className="text-6xl font-bold text-slate-900">8.1</div>
              <p className="text-xs text-slate-500 font-medium">Fall 2025 Survey</p>
              <p className="text-sm text-green-600 font-medium">0.3 increase from Spring 2025 (7.8)</p>
              <p className="text-sm text-slate-500">Out of 10.0 scale</p>
            </CardContent>
          </Card>

          {/* AVG MEAL COST */}
          <Card className="border-2 border-slate-300 shadow-md rounded-lg">
            <CardHeader className="pb-2">
              <CardTitle className="text-base font-semibold text-slate-900">Avg. Meal Cost</CardTitle>
              <p className="text-sm text-slate-500 mt-1">FCPM</p>
            </CardHeader>
            <CardContent className="pt-1">
              <div className="space-y-1">
                <div className="text-5xl font-bold text-slate-900">${avgMealCost}</div>
                <div className="text-sm text-slate-600">
                  <span className="font-medium">/ $4.09</span>
                </div>
                <div className="flex items-center gap-1.5 mt-2">
                  <span
                    className="text-sm px-2.5 py-1 rounded"
                    style={{ backgroundColor: "rgba(34, 197, 94, 0.1)", color: "#15803d" }}
                  >
                    Positive
                  </span>
                </div>
              </div>
            </CardContent>
          </Card>

          <Card className="border-2 border-slate-300 shadow-md rounded-lg">
            <CardHeader className="pb-3">
              <CardTitle className="text-sm font-medium text-slate-600 tracking-wide">TOTAL MEALS SERVED</CardTitle>
            </CardHeader>
            <CardContent className="space-y-3">
              <div className="text-6xl font-bold text-slate-900">{weeklyMealsServed.toLocaleString()}</div>
              <p className="text-sm text-red-600 font-medium">↑ 7.6% vs FY25</p>
              <p className="text-sm text-slate-500">FY25 same period: 179,240</p>
            </CardContent>
          </Card>

          <Card className="border-2 border-slate-300 shadow-md rounded-lg">
            <CardHeader className="pb-3">
              <CardTitle className="text-sm font-medium text-slate-600 tracking-wide">FOOD WASTE</CardTitle>
            </CardHeader>
            <CardContent className="space-y-3">
              <div className="text-6xl font-bold text-slate-900">
                {weeklyFoodWaste.toLocaleString()} <span className="text-xs align-super text-slate-600">lb</span>
              </div>
              <p className="text-sm text-slate-600 font-medium">{wasteRate}% waste rate</p>
              <p className="text-sm text-slate-500">From total production</p>
            </CardContent>
          </Card>

          {/* Ambassadors Satisfaction */}
          <Card className="border-2 border-slate-300 shadow-md rounded-lg">
            <CardHeader className="pb-3">
              <div className="flex items-start justify-between gap-2">
                <CardTitle className="text-sm font-medium text-slate-600 tracking-wide">
                  AMBASSADORS SATISFACTION
                </CardTitle>
                <div
                  className="text-xs px-2.5 py-1.5 rounded"
                  style={{ backgroundColor: "rgba(34, 197, 94, 0.1)", color: "#15803d" }}
                >
                  Target: 8.5
                </div>
              </div>
            </CardHeader>
            <CardContent className="space-y-3">
              <div className="text-6xl font-bold text-slate-900">{ambassadorOverallScore.toFixed(1)}</div>
              <p className="text-sm text-red-600 font-medium">
                {(8.5 - ambassadorOverallScore).toFixed(1)} below target (8.5)
              </p>
              <p className="text-sm text-slate-500">Out of 10.0 scale</p>
            </CardContent>
          </Card>
        </div>
      </section>

      {/* Charts Section */}
      <section className="mb-12">
        <div className="grid grid-cols-12 gap-6">
          {/* Weekly Meal Cost - takes more space */}
          <Card className="border-2 border-slate-300 shadow-md rounded-lg col-span-12 lg:col-span-5">
            <CardHeader className="pb-3">
              <div className="flex justify-between items-center">
                <div>
                  <CardTitle className="text-base font-semibold text-slate-900">Weekly Meal Cost</CardTitle>
                  <p className="text-sm text-slate-500 mt-2">FCPM trend FY26 vs FY25</p>
                </div>
                <span
                  className="text-sm px-3 py-1 bg-red-50 text-red-700 rounded"
                  style={{ backgroundColor: "rgba(136, 28, 28, 0.1)", color: "#881c1c" }}
                >
                  YTD: <span className="font-bold">${ytdMealCost}</span>
                </span>
              </div>
            </CardHeader>
            <CardContent>
              <ResponsiveContainer width="100%" height={300}>
                <LineChart data={mealCostData} margin={{ top: 5, right: 100, left: 0, bottom: 5 }}>
                  <CartesianGrid strokeDasharray="3 3" stroke="#e2e8f0" />
                  <XAxis dataKey="week" stroke="#64748b" style={{ fontSize: "13px" }} />
                  <YAxis
                    stroke="#64748b"
                    style={{ fontSize: "13px" }}
                    domain={[2, 6]}
                    tickFormatter={(value) => `$${value}`}
                  />
                  <Tooltip content={<CustomTooltip />} />
                  <Legend content={<CustomLegend />} />
                  <ReferenceLine
                    y={4.09}
                    stroke="#000000"
                    strokeDasharray="4 4"
                    strokeWidth={1.5}
                    strokeOpacity={0.9}
                    label={{
                      value: "Target",
                      position: "right",
                      fill: "#000000",
                      fontSize: 14,
                      fontWeight: 700,
                      offset: 25,
                    }}
                  />
                  <Line
                    type="monotone"
                    dataKey="fy26"
                    stroke="#881c1c"
                    strokeWidth={2.5}
                    name="FY26 Current"
                    dot={{ fill: "#881c1c", r: 1.5 }}
                    activeDot={{ r: 4 }}
                  />
                  <Line
                    type="monotone"
                    dataKey="fy25"
                    stroke="#002147"
                    strokeWidth={2}
                    name="FY25 Prior"
                    opacity={0.8}
                    dot={{ fill: "#002147", r: 1.5 }}
                    activeDot={{ r: 4 }}
                  />
                </LineChart>
              </ResponsiveContainer>
            </CardContent>
          </Card>

          <Card className="border-2 border-slate-300 shadow-md rounded-lg col-span-12 lg:col-span-4">
            <CardHeader className="pb-3">
              <div className="flex justify-between items-center gap-2">
                <div>
                  <CardTitle className="text-base font-semibold text-slate-900">Per Plate Cost</CardTitle>
                  <p className="text-sm text-slate-500 mt-2">Actual vs. Target by dining center</p>
                </div>
                <span
                  className="text-sm px-3 py-1.5 rounded-md font-semibold"
                  style={{ backgroundColor: "rgba(136, 28, 28, 0.1)", color: "#881c1c" }}
                >
                  Week {selectedWeek} Average: ${week12Average}
                </span>
              </div>
            </CardHeader>
            <CardContent className="space-y-6">
              {perPlateCostData.map((item, idx) => {
                const isOver = item.actual > item.target
                const percentFilled = isOver ? 100 : (item.actual / item.target) * 100

                let budgetStatus = ""
                let budgetColor = ""
                let deltaText = ""
                if (item.variance > 0.1) {
                  budgetStatus = "Over Budget"
                  budgetColor = "bg-red-100 text-red-700 border border-red-300"
                  deltaText = `$${Math.abs(item.variance).toFixed(2)}`
                } else if (item.variance < -0.1) {
                  budgetStatus = "Under Budget"
                  budgetColor = "bg-green-100 text-green-700 border border-green-300"
                  deltaText = `$${Math.abs(item.variance).toFixed(2)}`
                } else {
                  budgetStatus = "In Budget"
                  budgetColor = "bg-slate-100 text-slate-700 border border-slate-300"
                  deltaText = `$${Math.abs(item.variance).toFixed(2)}`
                }

                return (
                  <div key={idx} className="space-y-2.5">
                    <div className="flex justify-between items-baseline">
                      <span className="text-base font-bold text-slate-900">{item.location}</span>
                      <div className="flex items-baseline gap-1.5">
                        <div className="text-2xl font-bold" style={{ color: "#881c1c" }}>
                          ${item.actual.toFixed(2)}
                        </div>
                        <span className="text-sm text-slate-500">/ ${item.target.toFixed(2)}</span>
                      </div>
                    </div>
                    <div className="relative w-full h-5 bg-slate-200 rounded-md overflow-hidden">
                      <div
                        className="h-full rounded-md transition-all"
                        style={{ width: `${percentFilled}%`, backgroundColor: "#881c1c" }}
                      />
                    </div>
                    <div className="flex items-center gap-2">
                      <span className={`text-xs px-2.5 py-1 rounded-md font-semibold ${budgetColor}`}>
                        {budgetStatus} {deltaText}
                      </span>
                    </div>
                  </div>
                )
              })}
            </CardContent>
          </Card>

          {/* Food Waste - smaller */}
          <Card className="border-2 border-slate-300 shadow-md rounded-lg col-span-12 lg:col-span-3">
            <CardHeader className="pb-4">
              <CardTitle className="text-base font-bold text-slate-900">Food Waste Analysis</CardTitle>
              <p className="text-sm text-slate-500 mt-2">Week {selectedWeek} metrics</p>
            </CardHeader>
            <CardContent className="space-y-6">
              <div className="text-center space-y-2">
                <p className="text-xs font-semibold text-slate-500 tracking-wide">WASTE RATE</p>
                <div className="text-4xl font-bold text-slate-900">{wasteRate}%</div>
                <div className="inline-block px-3 py-1.5 bg-green-100 border-2 border-green-600 rounded-md">
                  <p className="text-sm font-bold text-green-800">Target: 5.0%</p>
                </div>
              </div>

              <div className="border-t border-slate-200" />

              <div className="space-y-2">
                <div className="flex justify-between items-baseline">
                  <span className="text-sm text-slate-600">Overproduction</span>
                  <div className="text-2xl font-bold text-slate-900">
                    {weeklyFoodWaste.toLocaleString()} <span className="text-xs text-slate-600">lb</span>
                  </div>
                </div>
                <div className="relative w-full h-4 bg-slate-200 rounded-full overflow-hidden">
                  <div
                    className="h-full rounded-full"
                    style={{ width: `${(weeklyFoodWaste / totalFoodProduction) * 100}%`, backgroundColor: "#ef4444" }}
                  />
                </div>
              </div>

              <div className="space-y-2">
                <div className="flex justify-between items-baseline">
                  <span className="text-sm text-slate-600">Food Production</span>
                  <div className="text-2xl font-bold text-slate-900">
                    {totalFoodProduction.toLocaleString()} <span className="text-xs text-slate-600">lb</span>
                  </div>
                </div>
                <div className="relative w-full h-4 bg-slate-200 rounded-full overflow-hidden">
                  <div className="h-full rounded-full" style={{ width: "100%", backgroundColor: "#881c1c" }} />
                </div>
              </div>
            </CardContent>
          </Card>
        </div>
      </section>

      {/* Additional Metrics Section */}
      <section className="mb-12">
        <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
          <Card className="border-2 border-slate-300 shadow-md rounded-lg">
            <CardHeader className="pb-4">
              <CardTitle className="text-lg font-bold text-slate-900">
                Student Survey Feedback vs Ambassador Feedback
              </CardTitle>
              <p className="text-sm text-slate-500 mt-1">Comparative satisfaction analysis</p>
            </CardHeader>
            <CardContent>
              <div className="space-y-6">
                <div>
                  <div className="text-center mb-3">
                    <h3 className="text-base font-bold text-slate-900">Taste</h3>
                  </div>
                  <div className="flex items-center justify-center gap-8">
                    <div className="flex flex-col items-center gap-2">
                      <div className="text-xs text-slate-500 font-medium">Students</div>
                      <div className="w-24 h-24 rounded-lg bg-slate-600 flex items-center justify-center shadow-md">
                        <span className="text-3xl font-bold text-white">8.1</span>
                      </div>
                    </div>
                    <div className="flex flex-col items-center gap-1">
                      <span className="text-red-600 text-sm font-semibold">-0.1</span>
                    </div>
                    <div className="flex flex-col items-center gap-2">
                      <div className="text-xs text-slate-500 font-medium">Ambassadors</div>
                      <div
                        className="w-24 h-24 rounded-lg flex items-center justify-center shadow-md"
                        style={{ backgroundColor: "#881c1c" }}
                      >
                        <span className="text-3xl font-bold text-white">{overallAverages.taste.toFixed(1)}</span>
                      </div>
                    </div>
                  </div>
                </div>

                <div>
                  <div className="text-center mb-3">
                    <h3 className="text-base font-bold text-slate-900">Cleanliness</h3>
                  </div>
                  <div className="flex items-center justify-center gap-8">
                    <div className="flex flex-col items-center gap-2">
                      <div className="text-xs text-slate-500 font-medium">Students</div>
                      <div className="w-24 h-24 rounded-lg bg-slate-600 flex items-center justify-center shadow-md">
                        <span className="text-3xl font-bold text-white">7.6</span>
                      </div>
                    </div>
                    <div className="flex flex-col items-center gap-1">
                      <span className="text-green-700 text-sm font-semibold">+0.2</span>
                    </div>
                    <div className="flex flex-col items-center gap-2">
                      <div className="text-xs text-slate-500 font-medium">Ambassadors</div>
                      <div
                        className="w-24 h-24 rounded-lg flex items-center justify-center shadow-md"
                        style={{ backgroundColor: "#881c1c" }}
                      >
                        <span className="text-3xl font-bold text-white">{overallAverages.cleanliness.toFixed(1)}</span>
                      </div>
                    </div>
                  </div>
                </div>

                <div>
                  <div className="text-center mb-3">
                    <h3 className="text-base font-bold text-slate-900">Friendliness</h3>
                  </div>
                  <div className="flex items-center justify-center gap-8">
                    <div className="flex flex-col items-center gap-2">
                      <div className="text-xs text-slate-500 font-medium">Students</div>
                      <div className="w-24 h-24 rounded-lg bg-slate-600 flex items-center justify-center shadow-md">
                        <span className="text-3xl font-bold text-white">8.3</span>
                      </div>
                    </div>
                    <div className="flex flex-col items-center gap-1">
                      <span className="text-red-600 text-sm font-semibold">-0.4</span>
                    </div>
                    <div className="flex flex-col items-center gap-2">
                      <div className="text-xs text-slate-500 font-medium">Ambassadors</div>
                      <div
                        className="w-24 h-24 rounded-lg flex items-center justify-center shadow-md"
                        style={{ backgroundColor: "#881c1c" }}
                      >
                        <span className="text-3xl font-bold text-white">{overallAverages.staff.toFixed(1)}</span>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </CardContent>
          </Card>

          <Card className="border-2 border-slate-300 shadow-md rounded-lg">
            <CardHeader className="pb-4">
              <div className="space-y-4">
                <div>
                  <CardTitle className="text-lg font-bold text-slate-900">Ambassador Feedback</CardTitle>
                  <p className="text-sm text-slate-500 mt-1">Core satisfaction metrics</p>
                </div>
                <Select value={selectedLocation} onValueChange={setSelectedLocation}>
                  <SelectTrigger className="w-full text-base">
                    <SelectValue placeholder="Select location" />
                  </SelectTrigger>
                  <SelectContent>
                    <SelectItem value="overall">Overall - All Locations</SelectItem>
                    {ambassadorScores.map((item) => (
                      <SelectItem key={item.location} value={item.location}>
                        {item.location}
                      </SelectItem>
                    ))}
                  </SelectContent>
                </Select>
              </div>
            </CardHeader>
            <CardContent>
              <div className="space-y-5">
                <div className="text-center pb-3 border-b border-slate-200">
                  <div className="text-sm text-slate-500 font-medium mb-2">Average Score</div>
                  <div className="text-5xl font-bold" style={{ color: "#881c1c" }}>
                    {displayedFeedback.average.toFixed(1)}
                  </div>
                </div>

                <div className="space-y-2">
                  <div className="flex justify-between items-center">
                    <span className="text-base font-semibold text-slate-900">Taste</span>
                    <span className="text-2xl font-bold" style={{ color: "#881c1c" }}>
                      {displayedFeedback.taste.toFixed(1)}
                    </span>
                  </div>
                  <div className="relative w-full h-3 bg-slate-200 rounded-full overflow-hidden">
                    <div
                      className="h-full rounded-full transition-all duration-300"
                      style={{
                        width: `${Math.min((displayedFeedback.taste / 8.5) * 100, 100)}%`,
                        backgroundColor: "#881c1c",
                      }}
                    />
                  </div>
                  {displayedFeedback.taste > 8.5 && <p className="text-xs text-green-700 font-medium">Above target</p>}
                </div>

                <div className="space-y-2">
                  <div className="flex justify-between items-center">
                    <span className="text-base font-semibold text-slate-900">Cleanliness</span>
                    <span className="text-2xl font-bold" style={{ color: "#881c1c" }}>
                      {displayedFeedback.cleanliness.toFixed(1)}
                    </span>
                  </div>
                  <div className="relative w-full h-3 bg-slate-200 rounded-full overflow-hidden">
                    <div
                      className="h-full rounded-full transition-all duration-300"
                      style={{
                        width: `${Math.min((displayedFeedback.cleanliness / 8.5) * 100, 100)}%`,
                        backgroundColor: "#881c1c",
                      }}
                    />
                  </div>
                  {displayedFeedback.cleanliness > 8.5 && (
                    <p className="text-xs text-green-700 font-medium">Above target</p>
                  )}
                </div>

                <div className="space-y-2">
                  <div className="flex justify-between items-center">
                    <span className="text-base font-semibold text-slate-900">Friendliness</span>
                    <span className="text-2xl font-bold" style={{ color: "#881c1c" }}>
                      {displayedFeedback.staff.toFixed(1)}
                    </span>
                  </div>
                  <div className="relative w-full h-3 bg-slate-200 rounded-full overflow-hidden">
                    <div
                      className="h-full rounded-full transition-all duration-300"
                      style={{
                        width: `${Math.min((displayedFeedback.staff / 8.5) * 100, 100)}%`,
                        backgroundColor: "#881c1c",
                      }}
                    />
                  </div>
                  {displayedFeedback.staff > 8.5 && <p className="text-xs text-green-700 font-medium">Above target</p>}
                </div>
              </div>
            </CardContent>
          </Card>

          {/* Bottom Left: Meals Served Trend */}
          <Card className="border-2 border-slate-300 shadow-md rounded-lg col-span-12 lg:col-span-1">
            <CardHeader className="pb-3">
              <div className="flex justify-between items-center">
                <div>
                  <CardTitle className="text-base font-semibold text-slate-900">Weekly # of Meals Served</CardTitle>
                  <p className="text-sm text-slate-500 mt-2">Meal volume FY26 vs FY25</p>
                </div>
                <span
                  className="text-sm px-3 py-1 bg-red-50 text-red-700 rounded"
                  style={{ backgroundColor: "rgba(136, 28, 28, 0.1)", color: "#881c1c" }}
                >
                  Week {currentWeek}: {weeklyMealsServed.toLocaleString()}
                </span>
              </div>
            </CardHeader>
            <CardContent>
              <ResponsiveContainer width="100%" height={300}>
                <LineChart data={mealsServedData} margin={{ top: 5, right: 30, left: 0, bottom: 5 }}>
                  <CartesianGrid strokeDasharray="3 3" stroke="#e2e8f0" />
                  <XAxis dataKey="week" stroke="#64748b" style={{ fontSize: "13px" }} />
                  <YAxis
                    stroke="#64748b"
                    style={{ fontSize: "13px" }}
                    domain={[150000, 250000]}
                    tickFormatter={(value) => `${(value / 1000).toFixed(0)}k`}
                  />
                  <Tooltip content={<CustomTooltip />} />
                  <Legend content={<CustomLegend />} />
                  <Line
                    type="monotone"
                    dataKey="fy26"
                    stroke="#881c1c"
                    strokeWidth={2.5}
                    name="FY26 Current"
                    dot={{ fill: "#881c1c", r: 1.5 }}
                    activeDot={{ r: 4 }}
                  />
                  <Line
                    type="monotone"
                    dataKey="fy25"
                    stroke="#002147"
                    strokeWidth={2}
                    name="FY25 Prior"
                    strokeDasharray="5 5"
                    opacity={0.8}
                    dot={{ fill: "#002147", r: 1.5 }}
                    activeDot={{ r: 4 }}
                  />
                </LineChart>
              </ResponsiveContainer>
            </CardContent>
          </Card>

          {/* Bottom Right: Food Usage Trend */}
          <Card className="border-2 border-slate-300 shadow-md rounded-lg col-span-12 lg:col-span-1">
            <CardHeader className="pb-3">
              <div className="flex justify-between items-center">
                <div>
                  <CardTitle className="text-base font-semibold text-slate-900">Weekly Food Usage</CardTitle>
                  <p className="text-sm text-slate-500 mt-2">Food expenditure FY26 vs FY25</p>
                </div>
                <span
                  className="text-sm px-3 py-1 bg-red-50 text-red-700 rounded"
                  style={{ backgroundColor: "rgba(136, 28, 28, 0.1)", color: "#881c1c" }}
                >
                  Week {currentWeek}: ${weeklyFoodUsage.toLocaleString("en-US")}
                </span>
              </div>
            </CardHeader>
            <CardContent>
              <ResponsiveContainer width="100%" height={300}>
                <LineChart data={foodUsageData} margin={{ top: 5, right: 30, left: 0, bottom: 5 }}>
                  <CartesianGrid strokeDasharray="3 3" stroke="#e2e8f0" />
                  <XAxis dataKey="week" stroke="#64748b" style={{ fontSize: "13px" }} />
                  <YAxis
                    stroke="#64748b"
                    style={{ fontSize: "13px" }}
                    domain={[500000, 1100000]}
                    tickFormatter={(value) => `${(value / 1000).toFixed(0)}k`}
                  />
                  <Tooltip content={<CustomTooltip />} />
                  <Legend content={<CustomLegend />} />
                  <Line
                    type="monotone"
                    dataKey="fy26"
                    stroke="#881c1c"
                    strokeWidth={2.5}
                    name="FY26 Current"
                    dot={{ fill: "#881c1c", r: 1.5 }}
                    activeDot={{ r: 4 }}
                  />
                  <Line
                    type="monotone"
                    dataKey="fy25"
                    stroke="#002147"
                    strokeWidth={2}
                    name="FY25 Prior"
                    strokeDasharray="5 5"
                    opacity={0.8}
                    dot={{ fill: "#002147", r: 1.5 }}
                    activeDot={{ r: 4 }}
                  />
                </LineChart>
              </ResponsiveContainer>
            </CardContent>
          </Card>
        </div>
      </section>

      <section className="mb-12">
        <Card className="border-2 border-slate-300 shadow-md rounded-lg">
          <CardHeader className="pb-4">
            <div className="space-y-4">
              <div>
                <CardTitle className="text-lg font-bold text-slate-900">Text & Tell Feedback</CardTitle>
                <p className="text-sm text-slate-500 mt-1">Weekly guest feedback highlights</p>
              </div>
              <div className="space-y-2">
                <div className="text-sm font-semibold text-slate-600 tracking-wide">LOCATION</div>
                <Select value={selectedTextTellLocation} onValueChange={setSelectedTextTellLocation}>
                  <SelectTrigger className="w-full text-base">
                    <SelectValue placeholder="Select location" />
                  </SelectTrigger>
                  <SelectContent>
                    <SelectItem value="Overall">Overall</SelectItem>
                    <SelectItem value="Worcester">Worcester Dining Commons</SelectItem>
                    <SelectItem value="Franklin">Franklin Dining Commons</SelectItem>
                    <SelectItem value="Hampshire">Hampshire Dining Commons</SelectItem>
                    <SelectItem value="Berkshire">Berkshire Dining Commons</SelectItem>
                    <SelectItem value="Blue Wall / Harvest">Blue Wall / Harvest</SelectItem>
                  </SelectContent>
                </Select>
              </div>
            </div>
          </CardHeader>
          <CardContent>
            {selectedTextTellLocation === "Overall" && (
              <>
                {/* Top Row: Positive and Negative Comments Side by Side */}
                <div className="grid grid-cols-2 gap-6 mb-6">
                  {/* Positive Comments Column */}
                  <div className="space-y-4">
                    <div className="flex items-center gap-2 mb-3">
                      <div className="w-3 h-3 rounded-full bg-green-600"></div>
                      <h3 className="text-base font-bold text-slate-900">Top Positive Comments</h3>
                    </div>
                    <div className="space-y-3">
                      {(() => {
                        const allPositive = Object.entries(locationComments)
                          .flatMap(([location, comments]) =>
                            comments.positive.filter((c) => c && c.trim()).map((comment) => ({ location, comment })),
                          )
                          .slice(0, 4)

                        if (allPositive.length === 0) {
                          return (
                            <div className="p-3 bg-slate-50 rounded-lg border border-slate-200">
                              <p className="text-sm text-slate-500 italic">No positive comments this week</p>
                            </div>
                          )
                        }

                        return allPositive.map(({ location, comment }, idx) => (
                          <div key={idx} className="p-3 bg-green-50 rounded-lg border border-green-200">
                            <p className="text-xs font-semibold text-green-700 mb-1">{location}</p>
                            <p className="text-sm text-slate-700">"{comment}"</p>
                          </div>
                        ))
                      })()}
                    </div>
                  </div>

                  {/* Negative Comments Column */}
                  <div className="space-y-4">
                    <div className="flex items-center gap-2 mb-3">
                      <div className="w-3 h-3 rounded-full bg-red-600"></div>
                      <h3 className="text-base font-bold text-slate-900">Top Negative Comments</h3>
                    </div>
                    <div className="space-y-3">
                      {(() => {
                        const allNegative = Object.entries(locationComments)
                          .flatMap(([location, comments]) =>
                            comments.negative.filter((c) => c && c.trim()).map((comment) => ({ location, comment })),
                          )
                          .slice(0, 4)

                        if (allNegative.length === 0) {
                          return (
                            <div className="p-3 bg-slate-50 rounded-lg border border-slate-200">
                              <p className="text-sm text-slate-500 italic">No negative comments this week</p>
                            </div>
                          )
                        }

                        return allNegative.map(({ location, comment }, idx) => (
                          <div key={idx} className="p-3 bg-red-50 rounded-lg border border-red-200">
                            <p className="text-xs font-semibold text-red-700 mb-1">{location}</p>
                            <p className="text-sm text-slate-700">"{comment}"</p>
                          </div>
                        ))
                      })()}
                    </div>
                  </div>
                </div>

                {/* Bottom Row: Overall Highlights and Areas to Improve Side by Side */}
                <div className="grid grid-cols-2 gap-6">
                  {/* Overall Highlights Section */}
                  <div className="w-full p-5 bg-white rounded-lg border border-slate-200">
                    <div className="flex items-center gap-2 mb-4">
                      <svg className="w-5 h-5 text-blue-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path
                          strokeLinecap="round"
                          strokeLinejoin="round"
                          strokeWidth={2}
                          d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"
                        />
                      </svg>
                      <h3 className="text-lg font-bold text-slate-900">Overall Highlights</h3>
                    </div>
                    <ul className="space-y-2.5 list-none">
                      {(() => {
                        const allPositiveWithLocation = Object.entries(locationComments).flatMap(
                          ([location, comments]) =>
                            comments.positive
                              .filter((c) => c && c.trim())
                              .map((comment) => ({ location, comment: comment.toLowerCase() })),
                        )

                        if (allPositiveWithLocation.length === 0) {
                          return <li className="text-sm text-slate-600 italic">No feedback data available this week</li>
                        }

                        const highlights: string[] = []

                        // Group by location to find patterns
                        const locationCounts = allPositiveWithLocation.reduce(
                          (acc, { location }) => {
                            acc[location] = (acc[location] || 0) + 1
                            return acc
                          },
                          {} as Record<string, number>,
                        )

                        // Identify top location
                        const topLocation = Object.entries(locationCounts).sort((a, b) => b[1] - a[1])[0]
                        if (topLocation && topLocation[1] >= 2) {
                          highlights.push(
                            `${topLocation[0]} receives multiple positive mentions, indicating consistent execution across service periods.`,
                          )
                        }

                        // Check for staff-related positive feedback
                        const staffPositive = allPositiveWithLocation.filter(
                          ({ comment }) =>
                            comment.includes("staff") ||
                            comment.includes("friendly") ||
                            comment.includes("service") ||
                            comment.includes("helpful"),
                        )
                        if (staffPositive.length >= 2) {
                          const locations = [...new Set(staffPositive.map((c) => c.location))].join(" and ")
                          highlights.push(
                            `${locations} feedback highlights staff interaction quality, with specific mentions of friendly and helpful service.`,
                          )
                        }

                        // Check for food quality mentions
                        const qualityPositive = allPositiveWithLocation.filter(
                          ({ comment }) =>
                            comment.includes("fresh") ||
                            comment.includes("delicious") ||
                            comment.includes("great") ||
                            comment.includes("excellent") ||
                            comment.includes("amazing"),
                        )
                        if (qualityPositive.length >= 2) {
                          const locations = [...new Set(qualityPositive.map((c) => c.location))].join(" and ")
                          highlights.push(
                            `${locations} comments cite food quality and freshness as strengths during this reporting period.`,
                          )
                        }

                        // Check for variety/options mentions
                        const varietyPositive = allPositiveWithLocation.filter(
                          ({ comment }) =>
                            comment.includes("variety") ||
                            comment.includes("option") ||
                            comment.includes("choice") ||
                            comment.includes("selection"),
                        )
                        if (varietyPositive.length >= 1) {
                          const locations = [...new Set(varietyPositive.map((c) => c.location))].join(" and ")
                          highlights.push(
                            `${locations} receives positive recognition for menu variety and selection options.`,
                          )
                        }

                        // If no specific patterns found, provide volume-based insight
                        if (highlights.length === 0) {
                          highlights.push(
                            `${allPositiveWithLocation.length} positive comment${allPositiveWithLocation.length !== 1 ? "s" : ""} received across dining locations this week.`,
                          )
                        }

                        return highlights.slice(0, 4).map((highlight, idx) => (
                          <li key={idx} className="flex items-start gap-2">
                            <span className="text-blue-600 font-bold mt-0.5">•</span>
                            <span className="text-sm text-slate-700 font-medium">{highlight}</span>
                          </li>
                        ))
                      })()}
                    </ul>
                  </div>

                  {/* Areas to Improve Section */}
                  <div className="w-full p-5 bg-white rounded-lg border border-slate-200">
                    <div className="flex items-center gap-2 mb-4">
                      <svg className="w-5 h-5 text-amber-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path
                          strokeLinecap="round"
                          strokeLinejoin="round"
                          strokeWidth={2}
                          d="M13 10V3L4 14h7v7l9-11h-7z"
                        />
                      </svg>
                      <h3 className="text-lg font-bold text-slate-900">Areas to Improve</h3>
                    </div>
                    <ul className="space-y-2.5 list-none">
                      {(() => {
                        const allNegativeWithLocation = Object.entries(locationComments).flatMap(
                          ([location, comments]) =>
                            comments.negative
                              .filter((c) => c && c.trim())
                              .map((comment) => ({ location, comment: comment.toLowerCase() })),
                        )

                        if (allNegativeWithLocation.length === 0) {
                          return (
                            <li className="text-sm text-slate-600 italic">
                              No critical operational gaps identified this week
                            </li>
                          )
                        }

                        const improvements: string[] = []

                        // Temperature issues
                        const tempIssues = allNegativeWithLocation.filter(
                          ({ comment }) =>
                            comment.includes("cold") ||
                            comment.includes("lukewarm") ||
                            comment.includes("temperature") ||
                            (comment.includes("warm") && !comment.includes("warming")),
                        )
                        if (tempIssues.length >= 1) {
                          const locations = [...new Set(tempIssues.map((c) => c.location))].join(" and ")
                          const specificItems = tempIssues
                            .map((c) => c.comment)
                            .join(" ")
                            .match(/cold\s+(\w+)|lukewarm\s+(\w+)/g)
                          const itemDetail = specificItems ? `, including reports of ${specificItems[0]}` : ""
                          improvements.push(
                            `${locations} comments cite food temperature control failures${itemDetail}. Immediate hot holding equipment audit required.`,
                          )
                        }

                        // Availability/stock issues
                        const availabilityIssues = allNegativeWithLocation.filter(
                          ({ comment }) =>
                            comment.includes("out of") ||
                            comment.includes("unavailable") ||
                            comment.includes("empty") ||
                            comment.includes("no ") ||
                            comment.includes("ran out"),
                        )
                        if (availabilityIssues.length >= 1) {
                          const locations = [...new Set(availabilityIssues.map((c) => c.location))].join(" and ")
                          improvements.push(
                            `${locations} reports multiple item unavailability incidents. Production forecasting and replenishment protocols require review.`,
                          )
                        }

                        // Cleanliness issues
                        const cleanIssues = allNegativeWithLocation.filter(
                          ({ comment }) =>
                            comment.includes("dirty") ||
                            comment.includes("mess") ||
                            comment.includes("clean") ||
                            comment.includes("gross") ||
                            comment.includes("hair"),
                        )
                        if (cleanIssues.length >= 1) {
                          const locations = [...new Set(cleanIssues.map((c) => c.location))].join(" and ")
                          const hasFoodSafety = cleanIssues.some(({ comment }) => comment.includes("hair"))
                          const severity = hasFoodSafety
                            ? "A complaint citing hair found in food signals breakdown in food handling hygiene procedures."
                            : "Cleanliness standards not maintained during service hours."
                          improvements.push(`${locations} feedback highlights sanitation failures. ${severity}`)
                        }

                        // Quality/taste issues
                        const qualityIssues = allNegativeWithLocation.filter(
                          ({ comment }) =>
                            comment.includes("bland") ||
                            comment.includes("taste") ||
                            comment.includes("quality") ||
                            comment.includes("overcooked") ||
                            comment.includes("undercooked") ||
                            comment.includes("dry") ||
                            comment.includes("soggy"),
                        )
                        if (qualityIssues.length >= 1) {
                          const locations = [...new Set(qualityIssues.map((c) => c.location))].join(" and ")
                          improvements.push(
                            `${locations} receives complaints about food quality execution. Recipe standardization and culinary training required.`,
                          )
                        }

                        // Staff issues
                        const staffIssues = allNegativeWithLocation.filter(
                          ({ comment }) =>
                            comment.includes("rude") ||
                            comment.includes("dismissive") ||
                            comment.includes("unfriendly") ||
                            comment.includes("staff"),
                        )
                        if (staffIssues.length >= 1) {
                          const locations = [...new Set(staffIssues.map((c) => c.location))].join(" and ")
                          improvements.push(
                            `${locations} comments report negative staff interaction. Customer service protocols and training intervention needed.`,
                          )
                        }

                        // High volume warning
                        if (allNegativeWithLocation.length >= 5) {
                          improvements.push(
                            `${allNegativeWithLocation.length} critical complaints received this week demand immediate management response and corrective action plan.`,
                          )
                        }

                        // Fallback if no patterns detected
                        if (improvements.length === 0) {
                          improvements.push(
                            `${allNegativeWithLocation.length} complaint${allNegativeWithLocation.length !== 1 ? "s" : ""} logged across locations requiring operational review.`,
                          )
                        }

                        return improvements.slice(0, 4).map((improvement, idx) => (
                          <li key={idx} className="flex items-start gap-2">
                            <span className="text-amber-600 font-bold mt-0.5">•</span>
                            <span className="text-sm text-slate-700 font-medium">{improvement}</span>
                          </li>
                        ))
                      })()}
                    </ul>
                  </div>
                </div>
              </>
            )}

            {/* Location-specific views (unchanged) */}
            {selectedTextTellLocation !== "Overall" && (
              <div className="grid grid-cols-2 gap-6">
                {/* Positive Comments */}
                <div className="space-y-4">
                  <div className="flex items-center gap-2 mb-3">
                    <div className="w-3 h-3 rounded-full bg-green-600"></div>
                    <h3 className="text-base font-bold text-slate-900">Top Positive Comments</h3>
                  </div>
                  <div className="space-y-3">
                    {(() => {
                      const locationMap: Record<string, string> = {
                        Worcester: "Worcester Commons",
                        Franklin: "Franklin Dining Commons",
                        Hampshire: "Hampshire Dining Commons",
                        Berkshire: "Berkshire Dining Commons",
                        "Blue Wall / Harvest": "Bluewall / Harvest",
                      }
                      const mappedLocation = locationMap[selectedTextTellLocation] || selectedTextTellLocation
                      const comments = locationComments[mappedLocation]?.positive || []
                      const filtered = comments.filter((c) => c && c.trim())

                      if (filtered.length === 0) {
                        return (
                          <div className="p-3 bg-slate-50 rounded-lg border border-slate-200">
                            <p className="text-sm text-slate-500 italic">No positive comments this week</p>
                          </div>
                        )
                      }

                      return filtered.map((comment, idx) => (
                        <div key={idx} className="p-3 bg-green-50 rounded-lg border border-green-200">
                          <p className="text-sm text-slate-700">"{comment}"</p>
                        </div>
                      ))
                    })()}
                  </div>
                </div>

                {/* Negative Comments */}
                <div className="space-y-4">
                  <div className="flex items-center gap-2 mb-3">
                    <div className="w-3 h-3 rounded-full bg-red-600"></div>
                    <h3 className="text-base font-bold text-slate-900">Top Negative Comments</h3>
                  </div>
                  <div className="space-y-3">
                    {(() => {
                      const locationMap: Record<string, string> = {
                        Worcester: "Worcester Commons",
                        Franklin: "Franklin Dining Commons",
                        Hampshire: "Hampshire Dining Commons",
                        Berkshire: "Berkshire Dining Commons",
                        "Blue Wall / Harvest": "Bluewall / Harvest",
                      }
                      const mappedLocation = locationMap[selectedTextTellLocation] || selectedTextTellLocation
                      const comments = locationComments[mappedLocation]?.negative || []
                      const filtered = comments.filter((c) => c && c.trim())

                      if (filtered.length === 0) {
                        return (
                          <div className="p-3 bg-slate-50 rounded-lg border border-slate-200">
                            <p className="text-sm text-slate-500 italic">No negative comments this week</p>
                          </div>
                        )
                      }

                      return filtered.map((comment, idx) => (
                        <div key={idx} className="p-3 bg-red-50 rounded-lg border border-red-200">
                          <p className="text-sm text-slate-700">"{comment}"</p>
                        </div>
                      ))
                    })()}
                  </div>
                </div>
              </div>
            )}
          </CardContent>
        </Card>
      </section>
    </main>
  )
}
